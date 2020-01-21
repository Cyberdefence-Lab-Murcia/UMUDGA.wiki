# Feature Statistics

This page will provide metrics and statistics for each of the features in the dataset, as described by the Data in Brief article.

## Content

- [Multiclass Experiment (MC-EX)](#multiclass-experiment-mc-ex)
  - [Features when considering the domain name as a string](#mc-ex-features-when-considering-the-domain-name-as-a-string)
  - [Features when considering the domain name as a collection of ![n]Grams](#mc-ex-features-when-considering-the-domain-name-as-a-collection-of-ngrams)
- [Binary Experiment (BI-EX)](#binary-experiment-bi-ex)
  - [Features when considering the domain name as a string](#bi-ex-features-when-considering-the-domain-name-as-a-string)
  - [Features when considering the domain name as a collection of ![n]Grams](#bi-ex-features-when-considering-the-domain-name-as-a-collection-of-ngrams)

## Multiclass Experiment (MC-EX)

In this experiment, the features are proposed as boxplots grouped according to their malware variant (along with the legitimate one).

### [MC-EX] Features when considering the domain name as a string

#### [MC-EX] Feature: NLP-N

[[/features/multiclass/jpg/nlp_n.jpg|alt="NLP-N"]]

#### [MC-EX] Feature: NLP-LC

##### [MC-EX] Feature: NLP-LC-C (Consonants)

[[/features/multiclass/jpg/nlp_lc_c.jpg|alt="NLP-LC-C"]]

##### [MC-EX] Feature: NLP-LC-V (Vowels)

[[/features/multiclass/jpg/nlp_lc_v.jpg|alt="NLP-LC-V"]]

#### [MC-EX] Feature: NLP-L-![x]

##### [MC-EX] Feature: NLP-L-FQDN (Fully qualified domain name)

[[/features/multiclass/jpg/nlp_l_fqdn.jpg|alt="NLP-L-FQDN"]]

##### [MC-EX] Feature: NLP-L-2DN (Second level domain name)

[[/features/multiclass/jpg/nlp_l_2dn.jpg|alt="NLP-L-2DN"]]

##### [MC-EX] Feature: NLP-L-ODN (Other levels domain name)

[[/features/multiclass/jpg/nlp_l_odn.jpg|alt="NLP-L-ODN"]]

#### [MC-EX] Feature: NLP-R-CON-![x]

##### [MC-EX] Feature: NLP-R-CON-FQDN (Fully qualified domain name)

[[/features/multiclass/jpg/nlp_r_con_fqdn.jpg|alt="NLP-R-CON-FQDN"]]

##### [MC-EX] Feature: NLP-R-CON-2DN (Second level domain name)

[[/features/multiclass/jpg/nlp_r_con_2dn.jpg|alt="NLP-R-CON-2DN"]]

##### [MC-EX] Feature: NLP-R-CON-ODN (Other levels domain name)

[[/features/multiclass/jpg/nlp_r_con_odn.jpg|alt="NLP-R-CON-ODN"]]

#### [MC-EX] Feature: NLP-R-LET-![x]

##### [MC-EX] Feature: NLP-R-LET-FQDN (Fully qualified domain name)

[[/features/multiclass/jpg/nlp_r_let_fqdn.jpg|alt="NLP-R-LET-FQDN"]]

##### [MC-EX] Feature: NLP-R-LET-2DN (Second level domain name)

[[/features/multiclass/jpg/nlp_r_let_2dn.jpg|alt="NLP-R-LET-2DN"]]

##### [MC-EX] Feature: NLP-R-LET-ODN (Other levels domain name)

[[/features/multiclass/jpg/nlp_r_let_odn.jpg|alt="NLP-R-LET-ODN"]]

#### [MC-EX] Feature: NLP-R-NUM-![x]

##### [MC-EX] Feature: NLP-R-NUM-FQDN (Fully qualified domain name)

[[/features/multiclass/jpg/nlp_r_num_fqdn.jpg|alt="NLP-R-NUM-FQDN"]]

##### [MC-EX] Feature: NLP-R-NUM-2DN (Second level domain name)

[[/features/multiclass/jpg/nlp_r_num_2dn.jpg|alt="NLP-R-NUM-2DN"]]

##### [MC-EX] Feature: NLP-R-NUM-ODN (Other levels domain name)

[[/features/multiclass/jpg/nlp_r_num_odn.jpg|alt="NLP-R-NUM-ODN"]]

#### [MC-EX] Feature: NLP-R-SYM-![x]

##### [MC-EX] Feature: NLP-R-SYM-FQDN (Fully qualified domain name)

[[/features/multiclass/jpg/nlp_r_sym_fqdn.jpg|alt="NLP-R-SYM-FQDN"]]

##### [MC-EX] Feature: NLP-R-SYM-2DN (Second level domain name)

[[/features/multiclass/jpg/nlp_r_sym_2dn.jpg|alt="NLP-R-SYM-2DN"]]

##### [MC-EX] Feature: NLP-R-SYM-ODN (Other levels domain name)

[[/features/multiclass/jpg/nlp_r_sym_odn.jpg|alt="NLP-R-SYM-ODN"]]

#### [MC-EX] Feature: NLP-R-VOW-![x]

##### [MC-EX] Feature: NLP-R-VOW-FQDN (Fully qualified domain name)

[[/features/multiclass/jpg/nlp_r_vow_fqdn.jpg|alt="NLP-R-VOW-FQDN"]]

##### [MC-EX] Feature: NLP-R-VOW-2DN (Second level domain name)

[[/features/multiclass/jpg/nlp_r_vow_2dn.jpg|alt="NLP-R-VOW-2DN"]]

##### [MC-EX] Feature: NLP-R-VOW-ODN (Other levels domain name)

[[/features/multiclass/jpg/nlp_r_vow_odn.jpg|alt="NLP-R-VOW-ODN"]]

### [MC-EX] Features when considering the domain name as a collection of ![n]Grams

#### [MC-EX] Feature: NLP-![n]G-25P

##### [MC-EX] Feature: NLP-1G-25P

[[/features/multiclass/jpg/nlp_1g_25p.jpg|alt="NLP-1G-25P"]]

##### [MC-EX] Feature: NLP-2G-25P

[[/features/multiclass/jpg/nlp_2g_25p.jpg|alt="NLP-2G-25P"]]

##### [MC-EX] Feature: NLP-3G-25P

[[/features/multiclass/jpg/nlp_3g_25p.jpg|alt="NLP-3G-25P"]]

#### [MC-EX] Feature: NLP-![n]G-50P

##### [MC-EX] Feature: NLP-1G-50P

[[/features/multiclass/jpg/nlp_1g_50p.jpg|alt="NLP-1G-50P"]]

##### [MC-EX] Feature: NLP-2G-50P

[[/features/multiclass/jpg/nlp_2g_50p.jpg|alt="NLP-2G-50P"]]

##### [MC-EX] Feature: NLP-3G-50P

[[/features/multiclass/jpg/nlp_3g_50p.jpg|alt="NLP-3G-50P"]]

#### [MC-EX] Feature: NLP-![n]G-75P

##### [MC-EX] Feature: NLP-1G-75P

[[/features/multiclass/jpg/nlp_1g_75p.jpg|alt="NLP-1G-75P"]]

##### [MC-EX] Feature: NLP-2G-75P

[[/features/multiclass/jpg/nlp_2g_75p.jpg|alt="NLP-2G-75P"]]

##### [MC-EX] Feature: NLP-3G-75P

[[/features/multiclass/jpg/nlp_3g_75p.jpg|alt="NLP-3G-75P"]]

#### [MC-EX] Feature: NLP-![n]G-COV

##### [MC-EX] Feature: NLP-1G-COV

[[/features/multiclass/jpg/nlp_1g_cov.jpg|alt="NLP-1G-COV"]]

##### [MC-EX] Feature: NLP-2G-COV

[[/features/multiclass/jpg/nlp_2g_cov.jpg|alt="NLP-2G-COV"]]

##### [MC-EX] Feature: NLP-3G-COV

[[/features/multiclass/jpg/nlp_3g_cov.jpg|alt="NLP-3G-COV"]]

#### [MC-EX] Feature: NLP-![n]G-DIST

##### [MC-EX] Feature: NLP-1G-DIST

[[/features/multiclass/jpg/nlp_1g_dist.jpg|alt="NLP-1G-DIST"]]

##### [MC-EX] Feature: NLP-2G-DIST

[[/features/multiclass/jpg/nlp_2g_dist.jpg|alt="NLP-2G-DIST"]]

##### [MC-EX] Feature: NLP-3G-DIST

[[/features/multiclass/jpg/nlp_3g_dist.jpg|alt="NLP-3G-DIST"]]

#### [MC-EX] Feature: NLP-![n]G-DST-CA

##### [MC-EX] Feature: NLP-1G-DST-CA

[[/features/multiclass/jpg/nlp_1g_dst_ca.jpg|alt="NLP-1G-DST-CA"]]

##### [MC-EX] Feature: NLP-2G-DST-CA

[[/features/multiclass/jpg/nlp_2g_dst_ca.jpg|alt="NLP-2G-DST-CA"]]

##### [MC-EX] Feature: NLP-3G-DST-CA

[[/features/multiclass/jpg/nlp_3g_dst_ca.jpg|alt="NLP-3G-DST-CA"]]

#### [MC-EX] Feature: NLP-![n]G-DST-CH

##### [MC-EX] Feature: NLP-1G-DST-CH

[[/features/multiclass/jpg/nlp_1g_dst_ch.jpg|alt="NLP-1G-DST-CH"]]

##### [MC-EX] Feature: NLP-2G-DST-CH

[[/features/multiclass/jpg/nlp_2g_dst_ch.jpg|alt="NLP-2G-DST-CH"]]

##### [MC-EX] Feature: NLP-3G-DST-CH

[[/features/multiclass/jpg/nlp_3g_dst_ch.jpg|alt="NLP-3G-DST-CH"]]

#### [MC-EX] Feature: NLP-![n]G-DST-EM

##### [MC-EX] Feature: NLP-1G-DST-EM

[[/features/multiclass/jpg/nlp_1g_dst_em.jpg|alt="NLP-1G-DST-EM"]]

##### [MC-EX] Feature: NLP-2G-DST-EM

[[/features/multiclass/jpg/nlp_2g_dst_em.jpg|alt="NLP-2G-DST-EM"]]

##### [MC-EX] Feature: NLP-3G-DST-EM

[[/features/multiclass/jpg/nlp_3g_dst_em.jpg|alt="NLP-3G-DST-EM"]]

#### [MC-EX] Feature: NLP-![n]G-DST-EU

##### [MC-EX] Feature: NLP-1G-DST-EU

[[/features/multiclass/jpg/nlp_1g_dst_eu.jpg|alt="NLP-1G-DST-EU"]]

##### [MC-EX] Feature: NLP-2G-DST-EU

[[/features/multiclass/jpg/nlp_2g_dst_eu.jpg|alt="NLP-2G-DST-EU"]]

##### [MC-EX] Feature: NLP-3G-DST-EU

[[/features/multiclass/jpg/nlp_3g_dst_eu.jpg|alt="NLP-3G-DST-EU"]]

#### [MC-EX] Feature: NLP-![n]G-DST-JI

##### [MC-EX] Feature: NLP-1G-DST-JI

[[/features/multiclass/jpg/nlp_1g_dst_ji.jpg|alt="NLP-1G-DST-JI"]]

##### [MC-EX] Feature: NLP-2G-DST-JI

[[/features/multiclass/jpg/nlp_2g_dst_ji.jpg|alt="NLP-2G-DST-JI"]]

##### [MC-EX] Feature: NLP-3G-DST-JI

[[/features/multiclass/jpg/nlp_3g_dst_ji.jpg|alt="NLP-3G-DST-JI"]]

#### [MC-EX] Feature: NLP-![n]G-DST-KL

##### [MC-EX] Feature: NLP-1G-DST-KL

[[/features/multiclass/jpg/nlp_1g_dst_kl.jpg|alt="NLP-1G-DST-KL"]]

##### [MC-EX] Feature: NLP-2G-DST-KL

[[/features/multiclass/jpg/nlp_2g_dst_kl.jpg|alt="NLP-2G-DST-KL"]]

##### [MC-EX] Feature: NLP-3G-DST-KL

[[/features/multiclass/jpg/nlp_3g_dst_kl.jpg|alt="NLP-3G-DST-KL"]]

#### [MC-EX] Feature: NLP-![n]G-DST-MA

##### [MC-EX] Feature: NLP-1G-DST-MA

[[/features/multiclass/jpg/nlp_1g_dst_ma.jpg|alt="NLP-1G-DST-MA"]]

##### [MC-EX] Feature: NLP-2G-DST-MA

[[/features/multiclass/jpg/nlp_2g_dst_ma.jpg|alt="NLP-2G-DST-MA"]]

##### [MC-EX] Feature: NLP-3G-DST-MA

[[/features/multiclass/jpg/nlp_3g_dst_ma.jpg|alt="NLP-3G-DST-MA"]]

#### [MC-EX] Feature: NLP-![n]G-E

##### [MC-EX] Feature: NLP-1G-E

[[/features/multiclass/jpg/nlp_1g_e.jpg|alt="NLP-1G-E"]]

##### [MC-EX] Feature: NLP-2G-E

[[/features/multiclass/jpg/nlp_2g_e.jpg|alt="NLP-2G-E"]]

##### [MC-EX] Feature: NLP-3G-E

[[/features/multiclass/jpg/nlp_3g_e.jpg|alt="NLP-3G-E"]]

#### [MC-EX] Feature: NLP-![n]G-KEN

##### [MC-EX] Feature: NLP-1G-KEN

[[/features/multiclass/jpg/nlp_1g_ken.jpg|alt="NLP-1G-KEN"]]

##### [MC-EX] Feature: NLP-2G-KEN

[[/features/multiclass/jpg/nlp_2g_ken.jpg|alt="NLP-2G-KEN"]]

##### [MC-EX] Feature: NLP-3G-KEN

[[/features/multiclass/jpg/nlp_3g_ken.jpg|alt="NLP-3G-KEN"]]

#### [MC-EX] Feature: NLP-![n]G-KUR

##### [MC-EX] Feature: NLP-1G-KUR

[[/features/multiclass/jpg/nlp_1g_kur.jpg|alt="NLP-1G-KUR"]]

##### [MC-EX] Feature: NLP-2G-KUR

[[/features/multiclass/jpg/nlp_2g_kur.jpg|alt="NLP-2G-KUR"]]

##### [MC-EX] Feature: NLP-3G-KUR

[[/features/multiclass/jpg/nlp_3g_kur.jpg|alt="NLP-3G-KUR"]]

#### [MC-EX] Feature: NLP-![n]G-MEAN

##### [MC-EX] Feature: NLP-1G-MEAN

[[/features/multiclass/jpg/nlp_1g_mean.jpg|alt="NLP-1G-MEAN"]]

##### [MC-EX] Feature: NLP-2G-MEAN

[[/features/multiclass/jpg/nlp_2g_mean.jpg|alt="NLP-2G-MEAN"]]

##### [MC-EX] Feature: NLP-3G-MEAN

[[/features/multiclass/jpg/nlp_3g_mean.jpg|alt="NLP-3G-MEAN"]]

#### [MC-EX] Feature: NLP-![n]G-NORM

##### [MC-EX] Feature: NLP-1G-NORM

[[/features/multiclass/jpg/nlp_1g_norm.jpg|alt="NLP-1G-NORM"]]

##### [MC-EX] Feature: NLP-2G-NORM

[[/features/multiclass/jpg/nlp_2g_norm.jpg|alt="NLP-2G-NORM"]]

##### [MC-EX] Feature: NLP-3G-NORM

[[/features/multiclass/jpg/nlp_3g_norm.jpg|alt="NLP-3G-NORM"]]

#### [MC-EX] Feature: NLP-![n]G-PEA

##### [MC-EX] Feature: NLP-1G-PEA

[[/features/multiclass/jpg/nlp_1g_pea.jpg|alt="NLP-1G-PEA"]]

##### [MC-EX] Feature: NLP-2G-PEA

[[/features/multiclass/jpg/nlp_2g_pea.jpg|alt="NLP-2G-PEA"]]

##### [MC-EX] Feature: NLP-3G-PEA

[[/features/multiclass/jpg/nlp_3g_pea.jpg|alt="NLP-3G-PEA"]]

#### [MC-EX] Feature: NLP-![n]G-PRO

##### [MC-EX] Feature: NLP-1G-PRO

[[/features/multiclass/jpg/nlp_1g_pro.jpg|alt="NLP-1G-PRO"]]

##### [MC-EX] Feature: NLP-2G-PRO

[[/features/multiclass/jpg/nlp_2g_pro.jpg|alt="NLP-2G-PRO"]]

##### [MC-EX] Feature: NLP-3G-PRO

[[/features/multiclass/jpg/nlp_3g_pro.jpg|alt="NLP-3G-PRO"]]

#### [MC-EX] Feature: NLP-![n]G-PSTD

##### [MC-EX] Feature: NLP-1G-PSTD

[[/features/multiclass/jpg/nlp_1g_pstd.jpg|alt="NLP-1G-PSTD"]]

##### [MC-EX] Feature: NLP-2G-PSTD

[[/features/multiclass/jpg/nlp_2g_pstd.jpg|alt="NLP-2G-PSTD"]]

##### [MC-EX] Feature: NLP-3G-PSTD

[[/features/multiclass/jpg/nlp_3g_pstd.jpg|alt="NLP-3G-PSTD"]]

#### [MC-EX] Feature: NLP-![n]G-PVAR

##### [MC-EX] Feature: NLP-1G-PVAR

[[/features/multiclass/jpg/nlp_1g_pvar.jpg|alt="NLP-1G-PVAR"]]

##### [MC-EX] Feature: NLP-2G-PVAR

[[/features/multiclass/jpg/nlp_2g_pvar.jpg|alt="NLP-2G-PVAR"]]

##### [MC-EX] Feature: NLP-3G-PVAR

[[/features/multiclass/jpg/nlp_3g_pvar.jpg|alt="NLP-3G-PVAR"]]

#### [MC-EX] Feature: NLP-![n]G-QMEAN

##### [MC-EX] Feature: NLP-1G-QMEAN

[[/features/multiclass/jpg/nlp_1g_qmean.jpg|alt="NLP-1G-QMEAN"]]

##### [MC-EX] Feature: NLP-2G-QMEAN

[[/features/multiclass/jpg/nlp_2g_qmean.jpg|alt="NLP-2G-QMEAN"]]

##### [MC-EX] Feature: NLP-3G-QMEAN

[[/features/multiclass/jpg/nlp_3g_qmean.jpg|alt="NLP-3G-QMEAN"]]

#### [MC-EX] Feature: NLP-![n]G-REP

##### [MC-EX] Feature: NLP-1G-REP

[[/features/multiclass/jpg/nlp_1g_rep.jpg|alt="NLP-1G-REP"]]

##### [MC-EX] Feature: NLP-2G-REP

[[/features/multiclass/jpg/nlp_2g_rep.jpg|alt="NLP-2G-REP"]]

##### [MC-EX] Feature: NLP-3G-REP

[[/features/multiclass/jpg/nlp_3g_rep.jpg|alt="NLP-3G-REP"]]

#### [MC-EX] Feature: NLP-![n]G-SKE

##### [MC-EX] Feature: NLP-1G-SKE

[[/features/multiclass/jpg/nlp_1g_ske.jpg|alt="NLP-1G-SKE"]]

##### [MC-EX] Feature: NLP-2G-SKE

[[/features/multiclass/jpg/nlp_2g_ske.jpg|alt="NLP-2G-SKE"]]

##### [MC-EX] Feature: NLP-3G-SKE

[[/features/multiclass/jpg/nlp_3g_ske.jpg|alt="NLP-3G-SKE"]]

#### [MC-EX] Feature: NLP-![n]G-SPE

##### [MC-EX] Feature: NLP-1G-SPE

[[/features/multiclass/jpg/nlp_1g_spe.jpg|alt="NLP-1G-SPE"]]

##### [MC-EX] Feature: NLP-2G-SPE

[[/features/multiclass/jpg/nlp_2g_spe.jpg|alt="NLP-2G-SPE"]]

##### [MC-EX] Feature: NLP-3G-SPE

[[/features/multiclass/jpg/nlp_3g_spe.jpg|alt="NLP-3G-SPE"]]

#### [MC-EX] Feature: NLP-![n]G-STD

##### [MC-EX] Feature: NLP-1G-STD

[[/features/multiclass/jpg/nlp_1g_std.jpg|alt="NLP-1G-STD"]]

##### [MC-EX] Feature: NLP-2G-STD

[[/features/multiclass/jpg/nlp_2g_std.jpg|alt="NLP-2G-STD"]]

##### [MC-EX] Feature: NLP-3G-STD

[[/features/multiclass/jpg/nlp_3g_std.jpg|alt="NLP-3G-STD"]]

#### [MC-EX] Feature: NLP-![n]G-SUMSQ

##### [MC-EX] Feature: NLP-1G-SUMSQ

[[/features/multiclass/jpg/nlp_1g_sumsq.jpg|alt="NLP-1G-SUMSQ"]]

##### [MC-EX] Feature: NLP-2G-SUMSQ

[[/features/multiclass/jpg/nlp_2g_sumsq.jpg|alt="NLP-2G-SUMSQ"]]

##### [MC-EX] Feature: NLP-3G-SUMSQ

[[/features/multiclass/jpg/nlp_3g_sumsq.jpg|alt="NLP-3G-SUMSQ"]]

#### [MC-EX] Feature: NLP-![n]G-TKUR

##### [MC-EX] Feature: NLP-1G-TKUR

[[/features/multiclass/jpg/nlp_1g_tkur.jpg|alt="NLP-1G-TKUR"]]

##### [MC-EX] Feature: NLP-2G-TKUR

[[/features/multiclass/jpg/nlp_2g_tkur.jpg|alt="NLP-2G-TKUR"]]

##### [MC-EX] Feature: NLP-3G-TKUR

[[/features/multiclass/jpg/nlp_3g_tkur.jpg|alt="NLP-3G-TKUR"]]

#### [MC-EX] Feature: NLP-![n]G-TPSTD

##### [MC-EX] Feature: NLP-1G-TPSTD

[[/features/multiclass/jpg/nlp_1g_tpstd.jpg|alt="NLP-1G-TPSTD"]]

##### [MC-EX] Feature: NLP-2G-TPSTD

[[/features/multiclass/jpg/nlp_2g_tpstd.jpg|alt="NLP-2G-TPSTD"]]

##### [MC-EX] Feature: NLP-3G-TPSTD

[[/features/multiclass/jpg/nlp_3g_tpstd.jpg|alt="NLP-3G-TPSTD"]]

#### [MC-EX] Feature: NLP-![n]G-TPVAR

##### [MC-EX] Feature: NLP-1G-TPVAR

[[/features/multiclass/jpg/nlp_1g_tpvar.jpg|alt="NLP-1G-TPVAR"]]

##### [MC-EX] Feature: NLP-2G-TPVAR

[[/features/multiclass/jpg/nlp_2g_tpvar.jpg|alt="NLP-2G-TPVAR"]]

##### [MC-EX] Feature: NLP-3G-TPVAR

[[/features/multiclass/jpg/nlp_3g_tpvar.jpg|alt="NLP-3G-TPVAR"]]

#### [MC-EX] Feature: NLP-![n]G-TSKE

##### [MC-EX] Feature: NLP-1G-TSKE

[[/features/multiclass/jpg/nlp_1g_tske.jpg|alt="NLP-1G-TSKE"]]

##### [MC-EX] Feature: NLP-2G-TSKE

[[/features/multiclass/jpg/nlp_2g_tske.jpg|alt="NLP-2G-TSKE"]]

##### [MC-EX] Feature: NLP-3G-TSKE

[[/features/multiclass/jpg/nlp_3g_tske.jpg|alt="NLP-3G-TSKE"]]

#### [MC-EX] Feature: NLP-![n]G-TSTD

##### [MC-EX] Feature: NLP-1G-TSTD

[[/features/multiclass/jpg/nlp_1g_tstd.jpg|alt="NLP-1G-TSTD"]]

##### [MC-EX] Feature: NLP-2G-TSTD

[[/features/multiclass/jpg/nlp_2g_tstd.jpg|alt="NLP-2G-TSTD"]]

##### [MC-EX] Feature: NLP-3G-TSTD

[[/features/multiclass/jpg/nlp_3g_tstd.jpg|alt="NLP-3G-TSTD"]]

#### [MC-EX] Feature: NLP-![n]G-TSUM

##### [MC-EX] Feature: NLP-1G-TSUM

[[/features/multiclass/jpg/nlp_1g_tsum.jpg|alt="NLP-1G-TSUM"]]

##### [MC-EX] Feature: NLP-2G-TSUM

[[/features/multiclass/jpg/nlp_2g_tsum.jpg|alt="NLP-2G-TSUM"]]

##### [MC-EX] Feature: NLP-3G-TSUM

[[/features/multiclass/jpg/nlp_3g_tsum.jpg|alt="NLP-3G-TSUM"]]

#### [MC-EX] Feature: NLP-![n]G-TSUMSQ

##### [MC-EX] Feature: NLP-1G-TSUMSQ

[[/features/multiclass/jpg/nlp_1g_tsumsq.jpg|alt="NLP-1G-TSUMSQ"]]

##### [MC-EX] Feature: NLP-2G-TSUMSQ

[[/features/multiclass/jpg/nlp_2g_tsumsq.jpg|alt="NLP-2G-TSUMSQ"]]

##### [MC-EX] Feature: NLP-3G-TSUMSQ

[[/features/multiclass/jpg/nlp_3g_tsumsq.jpg|alt="NLP-3G-TSUMSQ"]]

#### [MC-EX] Feature: NLP-![n]G-TVAR

##### [MC-EX] Feature: NLP-1G-TVAR

[[/features/multiclass/jpg/nlp_1g_tvar.jpg|alt="NLP-1G-TVAR"]]

##### [MC-EX] Feature: NLP-2G-TVAR

[[/features/multiclass/jpg/nlp_2g_tvar.jpg|alt="NLP-2G-TVAR"]]

##### [MC-EX] Feature: NLP-3G-TVAR

[[/features/multiclass/jpg/nlp_3g_tvar.jpg|alt="NLP-3G-TVAR"]]

#### [MC-EX] Feature: NLP-![n]G-VAR

##### [MC-EX] Feature: NLP-1G-VAR

[[/features/multiclass/jpg/nlp_1g_var.jpg|alt="NLP-1G-VAR"]]

##### [MC-EX] Feature: NLP-2G-VAR

[[/features/multiclass/jpg/nlp_2g_var.jpg|alt="NLP-2G-VAR"]]

##### [MC-EX] Feature: NLP-3G-VAR

[[/features/multiclass/jpg/nlp_3g_var.jpg|alt="NLP-3G-VAR"]]

## Binary Experiment (BI-EX)

In this experiment, the features are proposed as boxplots and as a distribution histogram, considering all malware variants as a single `malware` class.

### [BI-EX] Features when considering the domain name as a string

#### [BI-EX] Feature: NLP-N

[[/features/binary/jpg/nlp_n.jpg|alt="NLP-N"]]

#### [BI-EX] Feature: NLP-LC

##### [BI-EX] Feature: NLP-LC-C (Consonants)

[[/features/binary/jpg/nlp_lc_c.jpg|alt="NLP-LC-C"]]

##### [BI-EX] Feature: NLP-LC-V (Vowels)

[[/features/binary/jpg/nlp_lc_v.jpg|alt="NLP-LC-V"]]

#### [BI-EX] Feature: NLP-L-![x]

##### [BI-EX] Feature: NLP-L-FQDN (Fully qualified domain name)

[[/features/binary/jpg/nlp_l_fqdn.jpg|alt="NLP-L-FQDN"]]

##### [BI-EX] Feature: NLP-L-2DN (Second level domain name)

[[/features/binary/jpg/nlp_l_2dn.jpg|alt="NLP-L-2DN"]]

##### [BI-EX] Feature: NLP-L-ODN (Other levels domain name)

[[/features/binary/jpg/nlp_l_odn.jpg|alt="NLP-L-ODN"]]

#### [BI-EX] Feature: NLP-R-CON-![x]

##### [BI-EX] Feature: NLP-R-CON-FQDN (Fully qualified domain name)

[[/features/binary/jpg/nlp_r_con_fqdn.jpg|alt="NLP-R-CON-FQDN"]]

##### [BI-EX] Feature: NLP-R-CON-2DN (Second level domain name)

[[/features/binary/jpg/nlp_r_con_2dn.jpg|alt="NLP-R-CON-2DN"]]

##### [BI-EX] Feature: NLP-R-CON-ODN (Other levels domain name)

[[/features/binary/jpg/nlp_r_con_odn.jpg|alt="NLP-R-CON-ODN"]]

#### [BI-EX] Feature: NLP-R-LET-![x]

##### [BI-EX] Feature: NLP-R-LET-FQDN (Fully qualified domain name)

[[/features/binary/jpg/nlp_r_let_fqdn.jpg|alt="NLP-R-LET-FQDN"]]

##### [BI-EX] Feature: NLP-R-LET-2DN (Second level domain name)

[[/features/binary/jpg/nlp_r_let_2dn.jpg|alt="NLP-R-LET-2DN"]]

##### [BI-EX] Feature: NLP-R-LET-ODN (Other levels domain name)

[[/features/binary/jpg/nlp_r_let_odn.jpg|alt="NLP-R-LET-ODN"]]

#### [BI-EX] Feature: NLP-R-NUM-![x]

##### [BI-EX] Feature: NLP-R-NUM-FQDN (Fully qualified domain name)

[[/features/binary/jpg/nlp_r_num_fqdn.jpg|alt="NLP-R-NUM-FQDN"]]

##### [BI-EX] Feature: NLP-R-NUM-2DN (Second level domain name)

[[/features/binary/jpg/nlp_r_num_2dn.jpg|alt="NLP-R-NUM-2DN"]]

##### [BI-EX] Feature: NLP-R-NUM-ODN (Other levels domain name)

[[/features/binary/jpg/nlp_r_num_odn.jpg|alt="NLP-R-NUM-ODN"]]

#### [BI-EX] Feature: NLP-R-SYM-![x]

##### [BI-EX] Feature: NLP-R-SYM-FQDN (Fully qualified domain name)

[[/features/binary/jpg/nlp_r_sym_fqdn.jpg|alt="NLP-R-SYM-FQDN"]]

##### [BI-EX] Feature: NLP-R-SYM-2DN (Second level domain name)

[[/features/binary/jpg/nlp_r_sym_2dn.jpg|alt="NLP-R-SYM-2DN"]]

##### [BI-EX] Feature: NLP-R-SYM-ODN (Other levels domain name)

[[/features/binary/jpg/nlp_r_sym_odn.jpg|alt="NLP-R-SYM-ODN"]]

#### [BI-EX] Feature: NLP-R-VOW-![x]

##### [BI-EX] Feature: NLP-R-VOW-FQDN (Fully qualified domain name)

[[/features/binary/jpg/nlp_r_vow_fqdn.jpg|alt="NLP-R-VOW-FQDN"]]

##### [BI-EX] Feature: NLP-R-VOW-2DN (Second level domain name)

[[/features/binary/jpg/nlp_r_vow_2dn.jpg|alt="NLP-R-VOW-2DN"]]

##### [BI-EX] Feature: NLP-R-VOW-ODN (Other levels domain name)

[[/features/binary/jpg/nlp_r_vow_odn.jpg|alt="NLP-R-VOW-ODN"]]

### [BI-EX] Features when considering the domain name as a collection of ![n]Grams

#### [BI-EX] Feature: NLP-![n]G-25P

##### [BI-EX] Feature: NLP-1G-25P

[[/features/binary/jpg/nlp_1g_25p.jpg|alt="NLP-1G-25P"]]

##### [BI-EX] Feature: NLP-2G-25P

[[/features/binary/jpg/nlp_2g_25p.jpg|alt="NLP-2G-25P"]]

##### [BI-EX] Feature: NLP-3G-25P

[[/features/binary/jpg/nlp_3g_25p.jpg|alt="NLP-3G-25P"]]

#### [BI-EX] Feature: NLP-![n]G-50P

##### [BI-EX] Feature: NLP-1G-50P

[[/features/binary/jpg/nlp_1g_50p.jpg|alt="NLP-1G-50P"]]

##### [BI-EX] Feature: NLP-2G-50P

[[/features/binary/jpg/nlp_2g_50p.jpg|alt="NLP-2G-50P"]]

##### [BI-EX] Feature: NLP-3G-50P

[[/features/binary/jpg/nlp_3g_50p.jpg|alt="NLP-3G-50P"]]

#### [BI-EX] Feature: NLP-![n]G-75P

##### [BI-EX] Feature: NLP-1G-75P

[[/features/binary/jpg/nlp_1g_75p.jpg|alt="NLP-1G-75P"]]

##### [BI-EX] Feature: NLP-2G-75P

[[/features/binary/jpg/nlp_2g_75p.jpg|alt="NLP-2G-75P"]]

##### [BI-EX] Feature: NLP-3G-75P

[[/features/binary/jpg/nlp_3g_75p.jpg|alt="NLP-3G-75P"]]

#### [BI-EX] Feature: NLP-![n]G-COV

##### [BI-EX] Feature: NLP-1G-COV

[[/features/binary/jpg/nlp_1g_cov.jpg|alt="NLP-1G-COV"]]

##### [BI-EX] Feature: NLP-2G-COV

[[/features/binary/jpg/nlp_2g_cov.jpg|alt="NLP-2G-COV"]]

##### [BI-EX] Feature: NLP-3G-COV

[[/features/binary/jpg/nlp_3g_cov.jpg|alt="NLP-3G-COV"]]

#### [BI-EX] Feature: NLP-![n]G-DIST

##### [BI-EX] Feature: NLP-1G-DIST

[[/features/binary/jpg/nlp_1g_dist.jpg|alt="NLP-1G-DIST"]]

##### [BI-EX] Feature: NLP-2G-DIST

[[/features/binary/jpg/nlp_2g_dist.jpg|alt="NLP-2G-DIST"]]

##### [BI-EX] Feature: NLP-3G-DIST

[[/features/binary/jpg/nlp_3g_dist.jpg|alt="NLP-3G-DIST"]]

#### [BI-EX] Feature: NLP-![n]G-DST-CA

##### [BI-EX] Feature: NLP-1G-DST-CA

[[/features/binary/jpg/nlp_1g_dst_ca.jpg|alt="NLP-1G-DST-CA"]]

##### [BI-EX] Feature: NLP-2G-DST-CA

[[/features/binary/jpg/nlp_2g_dst_ca.jpg|alt="NLP-2G-DST-CA"]]

##### [BI-EX] Feature: NLP-3G-DST-CA

[[/features/binary/jpg/nlp_3g_dst_ca.jpg|alt="NLP-3G-DST-CA"]]

#### [BI-EX] Feature: NLP-![n]G-DST-CH

##### [BI-EX] Feature: NLP-1G-DST-CH

[[/features/binary/jpg/nlp_1g_dst_ch.jpg|alt="NLP-1G-DST-CH"]]

##### [BI-EX] Feature: NLP-2G-DST-CH

[[/features/binary/jpg/nlp_2g_dst_ch.jpg|alt="NLP-2G-DST-CH"]]

##### [BI-EX] Feature: NLP-3G-DST-CH

[[/features/binary/jpg/nlp_3g_dst_ch.jpg|alt="NLP-3G-DST-CH"]]

#### [BI-EX] Feature: NLP-![n]G-DST-EM

##### [BI-EX] Feature: NLP-1G-DST-EM

[[/features/binary/jpg/nlp_1g_dst_em.jpg|alt="NLP-1G-DST-EM"]]

##### [BI-EX] Feature: NLP-2G-DST-EM

[[/features/binary/jpg/nlp_2g_dst_em.jpg|alt="NLP-2G-DST-EM"]]

##### [BI-EX] Feature: NLP-3G-DST-EM

[[/features/binary/jpg/nlp_3g_dst_em.jpg|alt="NLP-3G-DST-EM"]]

#### [BI-EX] Feature: NLP-![n]G-DST-EU

##### [BI-EX] Feature: NLP-1G-DST-EU

[[/features/binary/jpg/nlp_1g_dst_eu.jpg|alt="NLP-1G-DST-EU"]]

##### [BI-EX] Feature: NLP-2G-DST-EU

[[/features/binary/jpg/nlp_2g_dst_eu.jpg|alt="NLP-2G-DST-EU"]]

##### [BI-EX] Feature: NLP-3G-DST-EU

[[/features/binary/jpg/nlp_3g_dst_eu.jpg|alt="NLP-3G-DST-EU"]]

#### [BI-EX] Feature: NLP-![n]G-DST-JI

##### [BI-EX] Feature: NLP-1G-DST-JI

[[/features/binary/jpg/nlp_1g_dst_ji.jpg|alt="NLP-1G-DST-JI"]]

##### [BI-EX] Feature: NLP-2G-DST-JI

[[/features/binary/jpg/nlp_2g_dst_ji.jpg|alt="NLP-2G-DST-JI"]]

##### [BI-EX] Feature: NLP-3G-DST-JI

[[/features/binary/jpg/nlp_3g_dst_ji.jpg|alt="NLP-3G-DST-JI"]]

#### [BI-EX] Feature: NLP-![n]G-DST-KL

##### [BI-EX] Feature: NLP-1G-DST-KL

[[/features/binary/jpg/nlp_1g_dst_kl.jpg|alt="NLP-1G-DST-KL"]]

##### [BI-EX] Feature: NLP-2G-DST-KL

[[/features/binary/jpg/nlp_2g_dst_kl.jpg|alt="NLP-2G-DST-KL"]]

##### [BI-EX] Feature: NLP-3G-DST-KL

[[/features/binary/jpg/nlp_3g_dst_kl.jpg|alt="NLP-3G-DST-KL"]]

#### [BI-EX] Feature: NLP-![n]G-DST-MA

##### [BI-EX] Feature: NLP-1G-DST-MA

[[/features/binary/jpg/nlp_1g_dst_ma.jpg|alt="NLP-1G-DST-MA"]]

##### [BI-EX] Feature: NLP-2G-DST-MA

[[/features/binary/jpg/nlp_2g_dst_ma.jpg|alt="NLP-2G-DST-MA"]]

##### [BI-EX] Feature: NLP-3G-DST-MA

[[/features/binary/jpg/nlp_3g_dst_ma.jpg|alt="NLP-3G-DST-MA"]]

#### [BI-EX] Feature: NLP-![n]G-E

##### [BI-EX] Feature: NLP-1G-E

[[/features/binary/jpg/nlp_1g_e.jpg|alt="NLP-1G-E"]]

##### [BI-EX] Feature: NLP-2G-E

[[/features/binary/jpg/nlp_2g_e.jpg|alt="NLP-2G-E"]]

##### [BI-EX] Feature: NLP-3G-E

[[/features/binary/jpg/nlp_3g_e.jpg|alt="NLP-3G-E"]]

#### [BI-EX] Feature: NLP-![n]G-KEN

##### [BI-EX] Feature: NLP-1G-KEN

[[/features/binary/jpg/nlp_1g_ken.jpg|alt="NLP-1G-KEN"]]

##### [BI-EX] Feature: NLP-2G-KEN

[[/features/binary/jpg/nlp_2g_ken.jpg|alt="NLP-2G-KEN"]]

##### [BI-EX] Feature: NLP-3G-KEN

[[/features/binary/jpg/nlp_3g_ken.jpg|alt="NLP-3G-KEN"]]

#### [BI-EX] Feature: NLP-![n]G-KUR

##### [BI-EX] Feature: NLP-1G-KUR

[[/features/binary/jpg/nlp_1g_kur.jpg|alt="NLP-1G-KUR"]]

##### [BI-EX] Feature: NLP-2G-KUR

[[/features/binary/jpg/nlp_2g_kur.jpg|alt="NLP-2G-KUR"]]

##### [BI-EX] Feature: NLP-3G-KUR

[[/features/binary/jpg/nlp_3g_kur.jpg|alt="NLP-3G-KUR"]]

#### [BI-EX] Feature: NLP-![n]G-MEAN

##### [BI-EX] Feature: NLP-1G-MEAN

[[/features/binary/jpg/nlp_1g_mean.jpg|alt="NLP-1G-MEAN"]]

##### [BI-EX] Feature: NLP-2G-MEAN

[[/features/binary/jpg/nlp_2g_mean.jpg|alt="NLP-2G-MEAN"]]

##### [BI-EX] Feature: NLP-3G-MEAN

[[/features/binary/jpg/nlp_3g_mean.jpg|alt="NLP-3G-MEAN"]]

#### [BI-EX] Feature: NLP-![n]G-NORM

##### [BI-EX] Feature: NLP-1G-NORM

[[/features/binary/jpg/nlp_1g_norm.jpg|alt="NLP-1G-NORM"]]

##### [BI-EX] Feature: NLP-2G-NORM

[[/features/binary/jpg/nlp_2g_norm.jpg|alt="NLP-2G-NORM"]]

##### [BI-EX] Feature: NLP-3G-NORM

[[/features/binary/jpg/nlp_3g_norm.jpg|alt="NLP-3G-NORM"]]

#### [BI-EX] Feature: NLP-![n]G-PEA

##### [BI-EX] Feature: NLP-1G-PEA

[[/features/binary/jpg/nlp_1g_pea.jpg|alt="NLP-1G-PEA"]]

##### [BI-EX] Feature: NLP-2G-PEA

[[/features/binary/jpg/nlp_2g_pea.jpg|alt="NLP-2G-PEA"]]

##### [BI-EX] Feature: NLP-3G-PEA

[[/features/binary/jpg/nlp_3g_pea.jpg|alt="NLP-3G-PEA"]]

#### [BI-EX] Feature: NLP-![n]G-PRO

##### [BI-EX] Feature: NLP-1G-PRO

[[/features/binary/jpg/nlp_1g_pro.jpg|alt="NLP-1G-PRO"]]

##### [BI-EX] Feature: NLP-2G-PRO

[[/features/binary/jpg/nlp_2g_pro.jpg|alt="NLP-2G-PRO"]]

##### [BI-EX] Feature: NLP-3G-PRO

[[/features/binary/jpg/nlp_3g_pro.jpg|alt="NLP-3G-PRO"]]

#### [BI-EX] Feature: NLP-![n]G-PSTD

##### [BI-EX] Feature: NLP-1G-PSTD

[[/features/binary/jpg/nlp_1g_pstd.jpg|alt="NLP-1G-PSTD"]]

##### [BI-EX] Feature: NLP-2G-PSTD

[[/features/binary/jpg/nlp_2g_pstd.jpg|alt="NLP-2G-PSTD"]]

##### [BI-EX] Feature: NLP-3G-PSTD

[[/features/binary/jpg/nlp_3g_pstd.jpg|alt="NLP-3G-PSTD"]]

#### [BI-EX] Feature: NLP-![n]G-PVAR

##### [BI-EX] Feature: NLP-1G-PVAR

[[/features/binary/jpg/nlp_1g_pvar.jpg|alt="NLP-1G-PVAR"]]

##### [BI-EX] Feature: NLP-2G-PVAR

[[/features/binary/jpg/nlp_2g_pvar.jpg|alt="NLP-2G-PVAR"]]

##### [BI-EX] Feature: NLP-3G-PVAR

[[/features/binary/jpg/nlp_3g_pvar.jpg|alt="NLP-3G-PVAR"]]

#### [BI-EX] Feature: NLP-![n]G-QMEAN

##### [BI-EX] Feature: NLP-1G-QMEAN

[[/features/binary/jpg/nlp_1g_qmean.jpg|alt="NLP-1G-QMEAN"]]

##### [BI-EX] Feature: NLP-2G-QMEAN

[[/features/binary/jpg/nlp_2g_qmean.jpg|alt="NLP-2G-QMEAN"]]

##### [BI-EX] Feature: NLP-3G-QMEAN

[[/features/binary/jpg/nlp_3g_qmean.jpg|alt="NLP-3G-QMEAN"]]

#### [BI-EX] Feature: NLP-![n]G-REP

##### [BI-EX] Feature: NLP-1G-REP

[[/features/binary/jpg/nlp_1g_rep.jpg|alt="NLP-1G-REP"]]

##### [BI-EX] Feature: NLP-2G-REP

[[/features/binary/jpg/nlp_2g_rep.jpg|alt="NLP-2G-REP"]]

##### [BI-EX] Feature: NLP-3G-REP

[[/features/binary/jpg/nlp_3g_rep.jpg|alt="NLP-3G-REP"]]

#### [BI-EX] Feature: NLP-![n]G-SKE

##### [BI-EX] Feature: NLP-1G-SKE

[[/features/binary/jpg/nlp_1g_ske.jpg|alt="NLP-1G-SKE"]]

##### [BI-EX] Feature: NLP-2G-SKE

[[/features/binary/jpg/nlp_2g_ske.jpg|alt="NLP-2G-SKE"]]

##### [BI-EX] Feature: NLP-3G-SKE

[[/features/binary/jpg/nlp_3g_ske.jpg|alt="NLP-3G-SKE"]]

#### [BI-EX] Feature: NLP-![n]G-SPE

##### [BI-EX] Feature: NLP-1G-SPE

[[/features/binary/jpg/nlp_1g_spe.jpg|alt="NLP-1G-SPE"]]

##### [BI-EX] Feature: NLP-2G-SPE

[[/features/binary/jpg/nlp_2g_spe.jpg|alt="NLP-2G-SPE"]]

##### [BI-EX] Feature: NLP-3G-SPE

[[/features/binary/jpg/nlp_3g_spe.jpg|alt="NLP-3G-SPE"]]

#### [BI-EX] Feature: NLP-![n]G-STD

##### [BI-EX] Feature: NLP-1G-STD

[[/features/binary/jpg/nlp_1g_std.jpg|alt="NLP-1G-STD"]]

##### [BI-EX] Feature: NLP-2G-STD

[[/features/binary/jpg/nlp_2g_std.jpg|alt="NLP-2G-STD"]]

##### [BI-EX] Feature: NLP-3G-STD

[[/features/binary/jpg/nlp_3g_std.jpg|alt="NLP-3G-STD"]]

#### [BI-EX] Feature: NLP-![n]G-SUMSQ

##### [BI-EX] Feature: NLP-1G-SUMSQ

[[/features/binary/jpg/nlp_1g_sumsq.jpg|alt="NLP-1G-SUMSQ"]]

##### [BI-EX] Feature: NLP-2G-SUMSQ

[[/features/binary/jpg/nlp_2g_sumsq.jpg|alt="NLP-2G-SUMSQ"]]

##### [BI-EX] Feature: NLP-3G-SUMSQ

[[/features/binary/jpg/nlp_3g_sumsq.jpg|alt="NLP-3G-SUMSQ"]]

#### [BI-EX] Feature: NLP-![n]G-TKUR

##### [BI-EX] Feature: NLP-1G-TKUR

[[/features/binary/jpg/nlp_1g_tkur.jpg|alt="NLP-1G-TKUR"]]

##### [BI-EX] Feature: NLP-2G-TKUR

[[/features/binary/jpg/nlp_2g_tkur.jpg|alt="NLP-2G-TKUR"]]

##### [BI-EX] Feature: NLP-3G-TKUR

[[/features/binary/jpg/nlp_3g_tkur.jpg|alt="NLP-3G-TKUR"]]

#### [BI-EX] Feature: NLP-![n]G-TPSTD

##### [BI-EX] Feature: NLP-1G-TPSTD

[[/features/binary/jpg/nlp_1g_tpstd.jpg|alt="NLP-1G-TPSTD"]]

##### [BI-EX] Feature: NLP-2G-TPSTD

[[/features/binary/jpg/nlp_2g_tpstd.jpg|alt="NLP-2G-TPSTD"]]

##### [BI-EX] Feature: NLP-3G-TPSTD

[[/features/binary/jpg/nlp_3g_tpstd.jpg|alt="NLP-3G-TPSTD"]]

#### [BI-EX] Feature: NLP-![n]G-TPVAR

##### [BI-EX] Feature: NLP-1G-TPVAR

[[/features/binary/jpg/nlp_1g_tpvar.jpg|alt="NLP-1G-TPVAR"]]

##### [BI-EX] Feature: NLP-2G-TPVAR

[[/features/binary/jpg/nlp_2g_tpvar.jpg|alt="NLP-2G-TPVAR"]]

##### [BI-EX] Feature: NLP-3G-TPVAR

[[/features/binary/jpg/nlp_3g_tpvar.jpg|alt="NLP-3G-TPVAR"]]

#### [BI-EX] Feature: NLP-![n]G-TSKE

##### [BI-EX] Feature: NLP-1G-TSKE

[[/features/binary/jpg/nlp_1g_tske.jpg|alt="NLP-1G-TSKE"]]

##### [BI-EX] Feature: NLP-2G-TSKE

[[/features/binary/jpg/nlp_2g_tske.jpg|alt="NLP-2G-TSKE"]]

##### [BI-EX] Feature: NLP-3G-TSKE

[[/features/binary/jpg/nlp_3g_tske.jpg|alt="NLP-3G-TSKE"]]

#### [BI-EX] Feature: NLP-![n]G-TSTD

##### [BI-EX] Feature: NLP-1G-TSTD

[[/features/binary/jpg/nlp_1g_tstd.jpg|alt="NLP-1G-TSTD"]]

##### [BI-EX] Feature: NLP-2G-TSTD

[[/features/binary/jpg/nlp_2g_tstd.jpg|alt="NLP-2G-TSTD"]]

##### [BI-EX] Feature: NLP-3G-TSTD

[[/features/binary/jpg/nlp_3g_tstd.jpg|alt="NLP-3G-TSTD"]]

#### [BI-EX] Feature: NLP-![n]G-TSUM

##### [BI-EX] Feature: NLP-1G-TSUM

[[/features/binary/jpg/nlp_1g_tsum.jpg|alt="NLP-1G-TSUM"]]

##### [BI-EX] Feature: NLP-2G-TSUM

[[/features/binary/jpg/nlp_2g_tsum.jpg|alt="NLP-2G-TSUM"]]

##### [BI-EX] Feature: NLP-3G-TSUM

[[/features/binary/jpg/nlp_3g_tsum.jpg|alt="NLP-3G-TSUM"]]

#### [BI-EX] Feature: NLP-![n]G-TSUMSQ

##### [BI-EX] Feature: NLP-1G-TSUMSQ

[[/features/binary/jpg/nlp_1g_tsumsq.jpg|alt="NLP-1G-TSUMSQ"]]

##### [BI-EX] Feature: NLP-2G-TSUMSQ

[[/features/binary/jpg/nlp_2g_tsumsq.jpg|alt="NLP-2G-TSUMSQ"]]

##### [BI-EX] Feature: NLP-3G-TSUMSQ

[[/features/binary/jpg/nlp_3g_tsumsq.jpg|alt="NLP-3G-TSUMSQ"]]

#### [BI-EX] Feature: NLP-![n]G-TVAR

##### [BI-EX] Feature: NLP-1G-TVAR

[[/features/binary/jpg/nlp_1g_tvar.jpg|alt="NLP-1G-TVAR"]]

##### [BI-EX] Feature: NLP-2G-TVAR

[[/features/binary/jpg/nlp_2g_tvar.jpg|alt="NLP-2G-TVAR"]]

##### [BI-EX] Feature: NLP-3G-TVAR

[[/features/binary/jpg/nlp_3g_tvar.jpg|alt="NLP-3G-TVAR"]]

#### [BI-EX] Feature: NLP-![n]G-VAR

##### [BI-EX] Feature: NLP-1G-VAR

[[/features/binary/jpg/nlp_1g_var.jpg|alt="NLP-1G-VAR"]]

##### [BI-EX] Feature: NLP-2G-VAR

[[/features/binary/jpg/nlp_2g_var.jpg|alt="NLP-2G-VAR"]]

##### [BI-EX] Feature: NLP-3G-VAR

[[/features/binary/jpg/nlp_3g_var.jpg|alt="NLP-3G-VAR"]]

[x]: http://chart.apis.google.com/chart?cht=tx&chl=x
[n]: http://chart.apis.google.com/chart?cht=tx&chl=n
