# 能力目录 (Capabilities)

Linxira Bio SDK 以 `<domain>.<verb>.v1` 版本化能力契约为唯一语义契约,贯穿 CLI、worker、MCP、GUI 与 SDK。当前目录共 **132 项能力**:129 可用 (available)、2 计划中 (planned)、1 实验性 (experimental)。

> 计划中的能力不可调用;实验性能力(`system.gui.v1`)仅限桌面应用。每项能力的双语详细文档位于仓库 `docs/capabilities/<id>/{en-US,zh-CN}.md`。

## system (3)
- `system.doctor.v1` — `linxira-bio doctor --json`
- `system.worker.v1` — `linxira-bio-worker <job-request.json>`
- `system.gui.v1` (experimental) — `linxira-bio-ui`

## environment (3)
- `environment.audit.v1` — `linxira-bio environment audit --json`
- `environment.plan.v1` — `linxira-bio environment plan <profile> --json`
- `environment.apply.v1` — `linxira-bio environment apply <profile> --json`

## runtime (1)
- `runtime.catalog.v1` — `linxira-bio runtime catalog --json`

## sequence (16)
- `sequence.stats.v1` — `linxira-bio sequence stats <input.fasta> --json`
- `sequence.ssr.v1` — `linxira-bio sequence ssr <input.fasta[.gz]> <output.tsv> --min-repeats 1:10,2:6,3:5,4:5,5:5,6:5 --backend rust --json`
- `sequence.extract.v1` — `linxira-bio sequence extract <input.fasta> <output.fasta> --id ID --json`
- `sequence.filter.v1` — `linxira-bio sequence filter <input.fasta> <output.fasta> --json`
- `sequence.reverse-complement.v1` — `linxira-bio sequence reverse-complement <input.fasta> <output.fasta> --json`
- `sequence.translate.v1` — `linxira-bio sequence translate <input.fasta> <output.fasta> --json`
- `sequence.orf.v1` — `linxira-bio sequence orf <input.fasta> <output.fasta> --json`
- `sequence.id.normalize.v1` — `linxira-bio sequence normalize-ids <input.fasta> <output.fasta> --json`
- `sequence.merge.v1` — `linxira-bio sequence merge <output.fasta> <input.fasta>... --json`
- `sequence.split.v1` — `linxira-bio sequence split <input.fasta> <output-dir> --json`
- `sequence.to-table.v1` — `linxira-bio sequence to-table <input.fasta> <output.csv|tsv> --json`
- `sequence.from-table.v1` — `linxira-bio sequence from-table <input.csv|tsv> <output.fasta> --json`
- `sequence.kmer.count.v1` — `linxira-bio sequence kmer-count <input.fasta> <output.tsv> --json`
- `sequence.consensus.v1` — `linxira-bio sequence consensus <input.alignment.fasta> <output.fasta> --threshold 0.5 --json`
- `sequence.shuffle.v1` — `linxira-bio sequence shuffle <input.fasta> <output.fasta> --seed 42 --json`
- `sequence.convert.biopython.v1` — `linxira-bio sequence convert <input> <output> [--input-format fasta|fastq|genbank|embl] [--output-format fasta|fastq|g…`

## simulate (3)
- `simulate.sequence.v1` — `linxira-bio simulate sequence <output.fasta> --count N --length N --gc 50 --seed 42 --json`
- `simulate.reads.v1` — `linxira-bio simulate reads <reference.fasta> <output.fastq> --read-length 150 --coverage 30 --paired --seed 42 --json`
- `simulate.cell.v1` — `linxira-bio simulate cell <output.tsv> --time 120 --seed 42 --json`

## primer (1)
- `primer.epcr.v1` — `linxira-bio primer epcr <reference.fasta> <primers.tsv> <output.tsv> --json`

## dataset (1)
- `dataset.inspect.v1` — `linxira-bio dataset inspect <input> --json`

## table (2)
- `table.export.v1` — `linxira-bio export table <input.json> <output> --json`
- `table.manipulate.v1` — `linxira-bio table manipulate <input.csv|tsv[.gz]> <output.csv|tsv> --json`

## annotation (8)
- `annotation.gxf.stats.v1` — `linxira-bio annotation stats <input.gff3|gtf> --json`
- `annotation.gxf.normalize.v1` — `linxira-bio annotation normalize <input.gff3|gtf> <output.gff3> --json`
- `annotation.gene-position.v1` — `linxira-bio annotation positions <input.gff3|gtf> <output.tsv> --json`
- `annotation.gxf.to-bed.v1` — `linxira-bio annotation to-bed <input.gff3|gtf> <output.bed> --json`
- `annotation.sequence.extract.v1` — `linxira-bio annotation extract <input.gff3|gtf> <reference.fasta> <output.fasta> --json`
- `annotation.structure.visualize.v1` — `linxira-bio annotation plot <input.gff3|gtf> <output.svg> --json`
- `annotation.go.normalize.v1` — `linxira-bio annotation go <input.csv|tsv> <output.tsv> --json`
- `annotation.eggnog.normalize.v1` — `linxira-bio annotation eggnog <input.tsv> <output.tsv> --json`

## genome (1)
- `genome.gene-density.v1` — `linxira-bio annotation gene-density <input.gff3|gtf> --json`

## benchmark (1)
- `benchmark.run.v1` — `linxira-bio benchmark run <capability> [role=path]... --backends rust --repeat N --output DIR --dataset-class CLASS --…`

## fastq (5)
- `fastq.qc.v1` — `linxira-bio fastq qc <input.fastq> --json`
- `fastq.trim.v1` — `linxira-bio fastq trim <input.fastq> <output.fastq> --json`
- `fastq.adapter.v1` — `linxira-bio fastq adapter-trim <input.fastq> <output.fastq> --json`
- `fastq.deduplicate.v1` — `linxira-bio fastq deduplicate <input.fastq> <output.fastq> --json`
- `fastq.subsample.v1` — `linxira-bio fastq subsample <input.fastq> <output.fastq> --target-count 10000 --json`

## interval (4)
- `interval.intersect.v1` — `linxira-bio interval intersect <left.bed> <right.bed> --json`
- `interval.merge.v1` — `linxira-bio interval merge <input.bed> <output.bed> --json`
- `interval.subtract.v1` — `linxira-bio interval subtract <left.bed> <right.bed> <output.bed> --json`
- `interval.closest.v1` — `linxira-bio interval closest <query.bed> <target.bed> <output.tsv> --json`

## peak (1)
- `peak.annotate.v1` — `linxira-bio peak annotate <peaks.bed> <annotation.gff3|gtf[.gz]> <output.tsv> --feature-type gene --json`

## alignment (8)
- `alignment.qc.v1` — `linxira-bio alignment qc <input.sam> --json`
- `alignment.bam-cram.qc.v1` — `linxira-bio alignment bam-cram-qc <input.bam|cram> <output.tsv> --json`
- `alignment.coverage.v1` — `linxira-bio alignment coverage <input.bam|cram> <output.tsv> --json`
- `alignment.bam-to-bigwig.v1` — `linxira-bio alignment bam-to-bigwig <input.bam|cram> <output.bw> --json`
- `alignment.short-read.v1` — `linxira-bio alignment short-read <reference.fasta> <reads.fastq> <output.bam> --threads 1 --json`
- `alignment.long-read.v1` — `linxira-bio alignment long-read <reference.fasta> <reads.fastq> <output.sam> --preset map-ont --threads 1 --json`
- `alignment.markdup.v1` — `linxira-bio alignment markdup <input.bam> <output.bam> --stats --json`
- `alignment.window-depth.v1` — `linxira-bio alignment window-depth <input.bam|cram> <output.windows.tsv> --window-size 10000 --json`

## variant (7)
- `variant.stats.v1` — `linxira-bio variant stats <input.vcf> --json`
- `variant.compare.v1` — `linxira-bio variant compare <left.vcf> <right.vcf> --json`
- `variant.filter.v1` — `linxira-bio variant filter <input.vcf> <output.vcf> --json`
- `variant.normalize.v1` — `linxira-bio variant normalize <input.vcf> <reference.fasta> <output.vcf> --json`
- `variant.to-table.v1` — `linxira-bio variant to-table <input.vcf> <output.tsv> --json`
- `variant.call.v1` — `linxira-bio variant call <sorted.bam|cram> <reference.fa> <output.vcf> --min-mq 20 --min-bq 13 --json`
- `variant.annotate.v1` — `linxira-bio variant annotate <input.vcf> <output.vcf> --database GRCh38.99 --json`

## structure (7)
- `structure.pdb.summary.v1` — `linxira-bio structure pdb <input.pdb> --json`
- `structure.viewer.v1` — `linxira-bio-ui <input.pdb|mmcif>`
- `structure.mmcif.summary.v1` — `linxira-bio structure mmcif-summary <input.cif|mmcif> --json`
- `structure.sequence.extract.v1` — `linxira-bio structure sequence <input.pdb|cif> --json`
- `structure.contact-map.v1` — `linxira-bio structure contact-map <input.pdb|cif> --cutoff 8 --atom CA --json`
- `structure.geometry.v1` — `linxira-bio structure geometry <input.pdb|cif> --atom CHAIN/RESIDUE/ATOM --atom CHAIN/RESIDUE/ATOM --json`
- `structure.superpose.v1` — `linxira-bio structure superpose <reference.pdb|cif> <mobile.pdb|cif> --atom CA --json`

## expression (11)
- `expression.differential.v1` — `linxira-bio workflow run org.linxira.bulk-expression-deseq2 <request.json> <output/result.json>`
- `expression.matrix.qc.v1` — `linxira-bio expression matrix-qc <matrix.csv|tsv> --json`
- `expression.normalize.v1` — `linxira-bio expression normalize <matrix.csv|tsv> <output.tsv> --method cpm --json`
- `expression.normalize.v2` — `linxira-bio expression normalize <matrix.csv|tsv> <output.tsv> --method tpm --lengths <lengths.csv|tsv> --json`
- `expression.pca.v1` — `linxira-bio expression pca <matrix.csv|tsv> --components 2 --json`
- `expression.cluster.v1` — `linxira-bio expression cluster <matrix.csv|tsv> --sample-clusters 2 --feature-clusters 4 --json`
- `expression.heatmap.v1` — `linxira-bio expression heatmap <matrix.csv|tsv> --top-features 50 --json`
- `expression.volcano.v1` — `linxira-bio expression volcano <differential.csv> <output.svg> --json`
- `expression.wgcna.v1` — `linxira-bio expression wgcna <expression.csv|tsv> <output.json> --json`
- `expression.quantify.v1` — `linxira-bio expression quantify r1.fq r2.fq --index salmon_idx --output quant.sf --json`
- `expression.batch-correct.v1` — `linxira-bio expression batch-correct <matrix.csv|tsv> <output.tsv> --sample-table <samples.csv|tsv> [--batch-column ba…`

## set (2)
- `set.venn.v1` — `linxira-bio set venn <sets.csv|tsv> --json`
- `set.upset.v1` — `linxira-bio set upset <sets.csv|tsv> --max-intersections 50 --json`

## protein (6)
- `protein.properties.v1` — `linxira-bio protein properties <proteins.fasta> --json`
- `protein.domain.parse.v1` — `linxira-bio protein domains <interproscan.tsv|hmmer.domtblout> --json`
- `protein.domain.visualize.v1` — `linxira-bio protein domain-plot <interproscan.tsv|hmmer.domtblout> <output.svg> --json`
- `protein.secondary-structure.v1` — `linxira-bio protein secondary-structure <structure.pdb|cif> <output.dssp> --json`
- `protein.af2.predict.v1` (planned)
- `protein.af3.server.v1` (planned)

## similarity (5)
- `similarity.blast.parse.v1` — `linxira-bio similarity blast-parse <blast.tsv|xml> --json`
- `similarity.blast.local.v1` — `linxira-bio similarity blast <query.fasta> <reference.fasta> <output.tsv> --program blastn --json`
- `similarity.diamond.v1` — `linxira-bio similarity diamond <query.fasta> <reference.fasta> <output.tsv> --mode blastp --json`
- `similarity.hmmer.v1` — `linxira-bio similarity hmmer <profile.hmm> <sequences.fasta> <output.domtblout> --mode hmmsearch --json`
- `similarity.reciprocal.v1` — `linxira-bio similarity rbh <forward.tsv|xml> <reverse.tsv|xml> --json`

## phylogeny (4)
- `phylogeny.tree.transform.v1` — `linxira-bio phylogeny tree <input.nwk> <output.nwk> --json`
- `phylogeny.distance.v1` — `linxira-bio phylogeny distance <input.alignment.fasta> <output.tsv> --model p-distance --json`
- `phylogeny.iqtree.v1` — `linxira-bio phylogeny iqtree <alignment> <output.newick> --json`
- `phylogeny.tree.visualize.v1` — `linxira-bio phylogeny tree-plot <input.nwk> <output.svg> --json`

## msa (2)
- `msa.muscle.v1` — `linxira-bio msa muscle <input.fasta> <output.fasta> --mode align --json`
- `msa.trimal.v1` — `linxira-bio msa trimal <input.alignment> <output.alignment> --mode automated1 --json`

## motif (3)
- `motif.meme.v1` — `linxira-bio motif meme <input.fasta> <output.meme> --json`
- `motif.visualize.v1` — `linxira-bio motif logo <input.meme> <output.svg> --json`
- `motif.mast.v1` — `linxira-bio motif mast <motif.meme> <sequences.fasta> <output.txt> --json`

## enrichment (5)
- `enrichment.overrepresentation.v1` — `linxira-bio enrichment custom <genes.txt|tsv> <associations.tsv> --json`
- `enrichment.go.v1` — `linxira-bio enrichment go <genes.txt|tsv> <associations.tsv> --json`
- `enrichment.kegg.v1` — `linxira-bio enrichment kegg <genes.txt|tsv> <associations.tsv> --json`
- `enrichment.gsea.v1` — `linxira-bio enrichment gsea <ranked.tsv> <gene-sets.tsv> --json`
- `enrichment.visualize.v1` — `linxira-bio enrichment visualize <genes.txt|tsv> <associations.tsv> <output.svg> --kind go --style bar --json`

## medical (10)
- `medical.cohort-table.qc.v1` — `linxira-bio medical cohort-qc <cohort.csv|tsv> --json`
- `medical.bulk-rnaseq.v1` — `linxira-bio workflow run org.linxira.bulk-expression-deseq2 <request.json> <output/result.json>`
- `medical.pathway-ruo.v1` — `linxira-bio medical pathway <genes.txt|csv|tsv> <associations.csv|tsv> --json`
- `medical.variant-cohort.v1` — `linxira-bio medical variant-cohort <cohort.vcf> --json`
- `medical.single-cell-qc.v1` — `linxira-bio medical single-cell-qc <counts.csv|tsv> --json`
- `medical.pharmacogenomics.v1` — `linxira-bio medical pharmacogenomics <input.vcf[.gz]> <output.tsv> --json`
- `medical.spatial-transcriptomics.v1` — `linxira-bio medical spatial-transcriptomics <matrix.mtx[.gz]> <features.tsv[.gz]> <barcodes.tsv[.gz]> <output.tsv> --j…`
- `medical.microbiome.v1` — `linxira-bio medical microbiome <reads.fa|fq> <output.tsv> --database <kraken2-db> [--confidence <fraction>] [--minimum…`
- `medical.survival.v1` — `linxira-bio medical survival <cohort.csv|tsv> <output-directory> --time-column COLUMN --event-column COLUMN --group-co…`
- `medical.metabolomics.v1` — `linxira-bio medical metabolomics <input.mzML[.gz]> <output.tsv> --json`

## comparative (4)
- `comparative.mcscanx.v1` — `linxira-bio comparative mcscanx <genes.tsv> <hits.blast> <output.collinearity> --json`
- `comparative.kaks.v1` — `linxira-bio comparative kaks <codon-alignment.axt> <output.tsv> <NG|LWL|LPB|YN> --json`
- `comparative.synteny.visualize.v1` — `linxira-bio comparative synteny-plot <anchors.tsv> <output.svg> [--style dual|multiple|micro|circular] --json`
- `comparative.dotplot.v1` — `linxira-bio comparative dotplot <query.fa> <reference.fa> <output.svg> [--width <px>] [--height <px>] [--kmer <size>] …`

## rna (1)
- `rna.secondary-structure.v1` — `linxira-bio rna secondary-structure <input.fa> <output.txt> [--temp <celsius>] --json`

## metagenomics (1)
- `metagenomics.classify.v1` — `linxira-bio metagenomics classify <reads.fa|fq> <output.tsv> --database <kraken2-db> [--confidence <fraction>] [--mini…`

## chemistry (3)
- `chemistry.descriptors.v1` — `linxira-bio chemistry descriptors <input.sdf> <output.tsv> --json`
- `chemistry.dock.v1` — `linxira-bio chemistry dock <receptor.pdbqt> <ligand.pdbqt> <output.pdbqt> --center-x F --center-y F --center-z F --siz…`
- `chemistry.conformers.v1` — `linxira-bio chemistry conformers <input.sdf> <output.sdf> --num-conformers 10 --seed 42 --json`

## plot (1)
- `plot.render.v1` — `linxira-bio workflow run org.linxira.visualization-matplotlib --request request.json --json`

## matrix (1)
- `matrix.from-npz.v1` — `linxira-bio matrix from-npz counts.npz counts.tsv --json`

## curve (1)
- `curve.fit.v1` — `linxira-bio curve fit curve.csv --model 4pl --json`

---

完整命令用法见 [[CLI-Reference|CLI 命令参考]]。
