# 变异检测流程文档

## install
requirements：
* snakemake
* python3

在python3环境中，安装snakemake。

```bash
conda create -n py35 python=3.5
source activate py35
conda install -c bioconda -c conda-forge snakemake
```

## quick start

依赖脚本目录

`/local_data1/pipeline/Resequencing/03.SNP_INDEL_detection`

```bash
pipe_dir=/local_data1/pipeline/Resequencing/03.SNP_INDEL_detection_v2

cd $work_dir
cp $pipe_dir/cluster.json ./ #REVISE
cp $pipe_dir/config.yaml ./  #REVISE

# output samples.json in current dir. Provide absolue path of fastq files.
python3 $pipe_dir/bin/samples2json.py --fastq_dir $fastq_dir

# run (use -np to check first)
snakemake --snakefile $pipe_dir/snakefile.py -j 8 --cluster-config cluster.json --cluster '$pipe_dir/bin/qsub.py' --latency-wait 50 --keep-going
```


## prepare
`/local_data1/pipeline/Resequencing/03.SNP_INDEL_detection_v2/`
* cluster.json：cp到项目文件夹，按需修改
* samples.json：生成
* config.yaml：cp到项目文件夹，按需修改

### samples.json

samples.json用samples2json.py脚本生成。给绝对路径。

```
python3 samples2json.py --fastq_dir /work/raw_data
```
sample名字格式
`sample_info_1.(clean.)(fastq|fq).gz`
- 下划线隔开第一个是sampleID，第三个为reads编号。
- 可带clean。后缀为fastq.gz，fq.gz，fastq，fq都可以。
- sampleID可包含 大小写字母，数字，`-`，`.`
- 如果sampleID为`XXX.add`形式，会认为是加测数据。存入sample的3和4.

```json
{
    "A-korps6": {
        "1": [
            "./A-korps6_FDMS190638411-1a_1.clean.fq.gz"
        ],
        "2": [
            "./A-korps6_FDMS190638411-1a_2.clean.fq.gz"
        ],
        "3": [
            "./A-korps6.add_FDMS190638411-1a_1.clean.fq.gz"
        ],
        "4": [
            "./A-korps6.add_FDMS190638411-1a_2.clean.fq.gz"
        ]
    }
}
```
raw_data文件夹可以多个子文件夹。所有文件夹下的匹配文件都会被记录。

```
.
├── A
│   ├── A-korps6_FDMS190638411-1a_1.clean.fq.gz
│   └── A-korps6_FDMS190638411-1a_2.clean.fq.gz
└── D
    ├── D-korps6_FDMS190638412-1a_1.clean.fq.gz
    └── D-korps6_FDMS190638412-1a_2.clean.fq.gz
```
### config.yaml
需要修改
* OUT_DIR:项目根目录
* ref：参考基因组
* gtf：参考gtf
* analysis：需要跑的步骤
* chr_num：覆盖图要画的染色体数目，及circos图要画的染色体数目。会选择长度最长的前n。
* window：覆盖图的window
* report config：报告配置

**gff**

gff事先转换成gtf

`/local_data1/work/xiaosiwei/software/annovar/gffread $gff -T -o $gtf`

**analysis**

选择需要跑的steps。理论上这些steps互不干扰，可以按需要的结果来选择。

例子：
1. 只选了sv。snakemake会根据sv的input关联找其他rule的output，（顺藤摸瓜）自动将mapping，及index和qc都跑上。其他不相关的都不会跑。
2. 之后又想看看depth覆盖度的图。加上了dedup。那么再跑的话，会跑depth_plot和map_stat。


有qc：mapping用qc输出的fastq比对

没有qc：mapping用原始fastq比对

```
analysis:
  - qc
  - dedup
  - mapping
  - snp_indel
  - sv
  - cnv
  - circos
  - snp_indel_anno
  - sv_anno
  - cnv_anno
  - report
```
### cluster.json
分析需要的内存，cpu，及哪个队列。
其中内存和cpu作为qsub 的 -vf l，m参数
cpu同时作为snakefile的rule中的threads。（待统一）

circos：3D med


## run
若环境中python3是可执行的。那么snakemake运行不需要`source activate py35`。
```bash
pipe_dir=/local_data1/pipeline/Resequencing/03.SNP_INDEL_detection_v2
snakemake --snakefile $pipe_dir/snakefile.py -j 8 --cluster-config cluster.json --cluster '$pipe_dir/bin/qsub.py' --latency-wait 50
```
* `-R` 用于从某处开始重跑，后续与之相关的都会跑
* `-f` 用于强制只跑某一个rule。如果不用分sample，可指定rule name。如果分sample，指定目标文件（即rule的output）
* `-np` 只打印bash脚本，不跑
* `-j` 一次可提交最大jobs数
* `--unlock` unlock 


## NOTES
convert命令报错不会终止或产生错误信息，但会在stdout中输出“convert command error”。为了报错之后也可以跑接下来的命令。

加测情况：第一次生成的samples.json在sample下面会有4个reads。rule fastq_merge会将13合并，24合并，存在00prepare/merge_fastq下面。并更新samples.json,保证每个reads下只有两个reads。QC和mapping必须有Merged.done才能执行。

