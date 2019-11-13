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

## 脚本
### 处理
#### anno_extract.awk
用genelist过滤annolist（blast注释结果），只包含genelist中包含的基因。
注意，genelist来自annovar的exonic.input第二列，不仅包含geneID还有transcriptID。因此匹配为注释表的第一列ID只要包含于genelist即可
genelist
```
xxx:ID1:xxxx
xxaaa:ID2:x3333
```
annolist
```
ID1	aa	aa
ID2	aa	aa
ID3	aa	aa
```
output
```
ID1	aa	aa
ID2	aa	aa
```
### 统计
#### snp_stat.py
用vcf-stats统计所有样本的snp.vcf，并输出统计结果。
snp.stat
![](media/15705227654165/15716420078012.jpg)
mut_type.stat
![](media/15705227654165/15716417324952.jpg)
#### indel_stat.py
 读取所有样本的indel.input.variant_function（来自annovar），统计全基因组和cds的各类型数据
 ![](media/15705227654165/15716418499392.jpg)

#### sv_len.py
读取所有样本的sv.vcf，提取”SVLEN“的长度。读一行，输出一行。写入是追加模式，因此脚本最开始要check结果文件是否存在，如果存在删除。

```
sampleA  499
```

修改：由每个长度统计个数，先读完存一个dict，然后再写出。改为逐行读取，输出每个sv的长度，不做统计。作图时使用histogram直接统计。

 
#### indel_len_stat.py
 
 输入：所有样本的input.variant_function（来自annovar）
 输出：indel.all.stat 和 indel.cds.stat
和sv_len脚本类似。 逐行统计长度，如果第一列为exonic，输出到cds。所有的都输出到all。
#### anno_stat.py
读取所有样本的input.variant_function（来自annovar），统计anno类型。 可以snp，indel，sv，cnv。
![](media/15705227654165/15716416936040.jpg)
### 作图
#### barplot.R
读取tab，分样本画柱状图。

```bash
sample  UTR3    UTR5    downstream      exonic  frameshift deletion     frameshift insertion    frameshift substitution int
A-korps6        498     309     6191    2908    1281    848     10      47609   3222    376     14      331     368     6
D-korps6        491     298     5948    2790    1241    816     10      44211   3156    374     5       315     343     6
```
![](media/15705227654165/15724248556190.jpg)



#### len_barplot.R
读取长度tab，分样本画直方图

```
Sample ID       Len
A-korps6        109
A-korps6        74
A-korps6        2056
```
![](media/15705227654165/15724248787444.jpg)


#### venn_plot.R
三个集合的维恩图。读取tab文件，只要每一列是一个集合，且一个数字代表一个类型就可以。
需要提供列名比如 `delly,lumpy,manta`

```
                1
        2
                3
4
5       5       5
                6
7               7
        8
        9       9
                10
                11
        12
13
                14
        15
                16
        17
```
##已有流程修改脚本
#### Gene_Annotation.py
增加-allgenes参数。
如果有，则注释全基因组。
如果没有，则要跑`get_target_gene_protein.py`脚本。（目前还是gff的版本。用于根据提供区域提取target gene的fasta）
增加-diamond参数
如果有，注释软件用diamond。

#### blast_database_v2.pl 
blast比对脚本，可拆分序列，可多任务投递。增加diamond比对。（program选择diamond即可）
config.txt中增加diamond软件路径，diamond各库的索引
```
perl /local_data1/pipeline/Resequencing/07.Gene_Annotation/pipeline/Annotation/02.gene_function/bin/blast_database_v2.pl --program diamond --kegg --category b --cuts 100 --queue res --cpu 30 target.gene.protein.fa 
```
####  auto_fun_ann_diamond.pl
输出运行blast_database完整脚本。在auto_fun_anno.pl上修改，使用blast_database_v2,并增加-program diamond.

## note
1. if语句若不想嵌套，可以用`if !whetherTrue : continue`。

2.

```
#delete output file if exists
try:
    os.remove(output)
except OSError:
    pass
```
3. python 


`with open(input_file, "r") as input_file`
报错。该文件已经打开。input_file名字和handler不要一样。
```
invalid file: <_io.TextIOWrapper name='./indel_cds.stat' mode='a' encoding='UTF-8'>
```
