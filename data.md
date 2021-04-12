# Search query       
Web of Science:   
```
TS=(«crowd violence») OR TS=(«crowd intelligence») OR TS=(«crowd madness») OR TS=(«crowd wisdom») OR TS=(«irrational crowd») OR TS=(«rational crowd») OR TS=(«creative crowd»)
```
This resulted with 3025 publications. We downloaded them manually by 500 (files in other file format, full descriptions with cited references). We created the file 'savedrecs_all.txt'.

# Preliminary analysis - RUN 1
We needed to find out if our search results are full, that's we used a saturation search (to see what works are cited a lot, but are not included to our dataset).    
## WoS2Pajek    
We proceeded the file in WoS2Pajek (don't forget to push the right button and Edit WoS2Pajek with IDLE - Run - Run module). 
```
** WoS2Pajek 1.5 
by V. Batagelj, February 23, 2017 / March 23, 2007

WoS2Pajek parameters
WoS  dir:  C:\wos2pajek15 (1)
ML   dir:  c:\Python27\Lib\site-packages\MontyLingua-2.1\Python
Proj dir:  C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds
WoS file:  C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Crowds/savedrecs_all.txt
MaxNum  :  1000000
step    :  200
ISI name:  True
clean   :  True
keywords:  [True, True, True, False]
titles  :  True
index   :  True

****** MontyLingua v.2.1 ******
***** by hugo@media.mit.edu *****
Lemmatiser OK!
Custom Lexicon Found! Now Loading!
Fast Lexicon Found! Now Loading!
Lexicon OK!
LexicalRuleParser OK!
ContextualRuleParser OK!
Commonsense OK!
Semantic Interpreter OK!
Loading Morph Dictionary!
*********************************

started: Wed Apr  7 22:49:55 2021
....
>>> End of processing of WoS file
number of works      =  99516
number of authors    =  79464
number of journals   =  12261
number of keywords   =  7630
number of records    =  3025
number of duplicates =  2
clean WoS data  : clean.WoS
works + titles  : titles.csv
works index file: vtxIndex.txt

*** FILES:
year of publication partition: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\Year.clu
described / cited only partition: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\DC.clu
number of pages vector: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\NP.vec
citation network: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\Cite.net
works X journals network: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\WJ.net
works X keywords network: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\WK.net
works X authors  network: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\WA.net
finished: Wed Apr  7 22:53:51 2021
time used:  0:03:56.031000
***
```
## Citation network analysis
Info    
```
1. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\Cite.net (99516)
==============================================================================
Number of vertices (n): 99516
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                120312              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                 70              0
```
Indegree centrality     
DC partition    
```
1. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\DC.clu (99516)
==============================================================================
Dimension: 99516
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     96493   96.9623     96493   96.9623 Ariely D, 2000, J EXP PSYCHOL-APPL, V6, P130
         1      3023    3.0377     99516  100.0000 FIECHTER JL, 2021, COGN RES, V6, ARTN 5
 ----------------------------------------------------------------
       Sum     99516  100.0000
```
Operations -- Network + Partition -- Extract subnetwork [0]     
Operations -- Vector + Partition -- Extract subvector [0]      
Indegree -- 2. Extracting from V1 vertices determined by C1 [0] (96493) -- +200: 
```
         1      1534                    166.0000   Surowiecki James, 2005, WISDOM CROWDS
         2         7                    157.0000   Galton F, 1907, NATURE, V75, P450
         3        31                    150.0000   Surowiecki J., 2004, EC SOC NATIONS
         4       190                    124.0000   Lorenz J, 2011, P NATL ACAD SCI USA, V108, P9020
         5       114                    110.0000   Howe J, 2006, WIRED MAGAZINE, V14, P1
         6      2426                    109.0000   Surowiecki J., 2004, WISDOM CROWDS
         7      1019                     76.0000   Brabham Daren C., 2008, CONVERGENCE, V14, P75
         8        98                     57.0000   Estelles-Arolas E, 2012, J INF SCI, V38, P189
         9       147                     51.0000   Poetz MK, 2012, J PROD INNOVAT MANAG, V29, P245
        10      1777                     45.0000   Doan A, 2011, COMMUN ACM, V54, P86
        11        11                     45.0000   Hong L, 2004, P NATL ACAD SCI USA, V101, P16385
        12       586                     45.0000   HELBING D, 1995, PHYS REV E, V51, P4282
        13      4218                     45.0000   Wolfers J, 2004, J ECON PERSPECT, V18, P107
        14      4211                     45.0000   Page S. E., 2007, DIFFERENCE POWER DIV
        15       585                     44.0000   Helbing D, 2000, NATURE, V407, P487
        16        71                     44.0000   Bayus BL, 2013, MANAGE SCI, V59, P226
        17      3930                     43.0000   Larrick RP, 2006, MANAGE SCI, V52, P111
        18        68                     43.0000   Afuah A, 2012, ACAD MANAGE REV, V37, P355
        19      1095                     43.0000   Woolley AW, 2010, SCIENCE, V330, P686
        20      1112                     41.0000   Ganti RK, 2011, IEEE COMMUN MAG, V49, P32
        21       948                     40.0000   Chen HL, 2014, REV FINANC STUD, V27, P1367
        22       667                     40.0000   BIKHCHANDANI S, 1992, J POLIT ECON, V100, P992
        23        34                     39.0000   Vul E, 2008, PSYCHOL SCI, V19, P645
        24       702                     37.0000   Mollick E, 2014, J BUS VENTURING, V29, P1
        25       174                     37.0000   Budescu DV, 2015, MANAGE SCI, V61, P267
        26      1791                     36.0000   Howe J, 2008, CROWDSOURCING WHY PO
        27      2163                     36.0000   Raykar VC, 2010, J MACH LEARN RES, V11, P1297
        28      3714                     35.0000   Soll JB, 2009, J EXP PSYCHOL LEARN, V35, P780
        29      2158                     35.0000   Kittur A, 2008, CHI 2008: 26TH ANNUAL CHI CONFERENCE ON HUMAN FACTORS IN COMPUTING SYSTEMS VOLS 1 AND 2, CONFERENCE PROCEEDINGS, P453
        30        10                     33.0000   Herzog SM, 2009, PSYCHOL SCI, V20, P231
        31      7429                     32.0000   CLEMEN RT, 1989, INT J FORECASTING, V5, P559
        32      7307                     32.0000   Hayek FA, 1945, AM ECON REV, V35, P519
        33     14138                     32.0000   Surowiecki J., 2005, WISDOM CROWDS WHY MA
        34       390                     32.0000   Brabham DC, 2010, INFORM COMMUN SOC, V13, P1122
        35       310                     32.0000   Hastie R, 2005, PSYCHOL REV, V112, P494
        36      2418                     32.0000   Giles J, 2005, NATURE, V438, P900
        37      3524                     31.0000   TVERSKY A, 1974, SCIENCE, V185, P1124
        38       185                     30.0000   HOGARTH RM, 1978, ORGAN BEHAV HUM PERF, V21, P40
        39      2705                     29.0000   Jeppesen LB, 2010, ORGAN SCI, V21, P1016
        40       191                     28.0000   LORGE I, 1958, PSYCHOL BULL, V55, P337
        41        79                     28.0000   Boudreau KJ, 2011, MANAGE SCI, V57, P843
        42       198                     27.0000   Mollick E, 2016, MANAGE SCI, V62, P1533
        43      1575                     27.0000   BANERJEE AV, 1992, Q J ECON, V107, P797
        44      5817                     27.0000   Armstrong JS, 2001, INT SER OPER RES MAN, V30, P417
        45     10675                     27.0000   Bonabeau E, 2009, MIT SLOAN MANAGE REV, V50, P45
        46       324                     27.0000   Mannes AE, 2014, J PERS SOC PSYCHOL, V107, P276
        47      2148                     27.0000   Dawid P., 1979, APPL STAT, V28, P20
        48      4151                     27.0000   Quinn AJ, 2011, 29TH ANNUAL CHI CONFERENCE ON HUMAN FACTORS IN COMPUTING SYSTEMS, P1403
        49       956                     26.0000   KAHNEMAN D, 1979, ECONOMETRICA, V47, P263
        50      1754                     26.0000   Simmons JP, 2011, J CONSUM RES, V38, P1
        51     13527                     26.0000   Levy P, 1997, COLLECTIVE INTELLIGE
        52       316                     26.0000   Koriat A, 2012, SCIENCE, V336, P360
        53      2168                     26.0000   Snow Rion, 2008, P C EMP METH NAT LAN, P254
        54      4195                     26.0000   Golub B, 2010, AM ECON J-MICROECON, V2, P112
        55      3698                     25.0000   Krause J, 2010, TRENDS ECOL EVOL, V25, P28
        56      1799                     25.0000   Kittur Aniket, 2013, P 2013 C COMP SUPP C, P1301
        57      2150                     25.0000   Ipeirotis P.G., 2010, P ACM SIGKDD WORKSH, P64
        58      4170                     25.0000   von Ahn L, 2006, COMPUTER, V39, P92
        59      3915                     24.0000   Davis-Stober CP, 2014, DECISION, V1, P79
        60     31257                     24.0000   Stott C, 1998, SOCIOLOGY, V32, P353
        61      6539                     24.0000   von Ahn L, 2008, SCIENCE, V321, P1465
        62       173                     24.0000   Becker J, 2017, P NATL ACAD SCI USA, V114, pE5070
        63      9393                     24.0000   Schenk E, 2011, J INNOV ECON MANAG, P93
        64      2092                     24.0000   Stott C, 1998, EUR J SOC PSYCHOL, V28, P509
        65       507                     23.0000   Deb K, 2002, IEEE T EVOLUT COMPUT, V6, P182
        66      7953                     23.0000   Muchnik L, 2013, SCIENCE, V341, P647
        67       448                     23.0000   Terwiesch C, 2008, MANAGE SCI, V54, P1529
        68       170                     23.0000   Zheng HC, 2011, INT J ELECTRON COMM, V15, P57
        69     19158                     23.0000   Yang DJ, 2012, MOBICOM 12: PROCEEDINGS OF THE 18TH ANNUAL INTERNATIONAL CONFERENCE ON MOBILE COMPUTING AND NETWORKING, P173
        70      2076                     23.0000   REICHER SD, 1984, EUR J SOC PSYCHOL, V14, P1
        71      1804                     22.0000   Leimeister JM, 2009, J MANAGE INFORM SYST, V26, P197
        72      7113                     22.0000   Hassner T, 2012, 2012 IEEE COMP SOC C, P1
        73     12997                     22.0000   Franklin M. J., 2011, P61
        74      3169                     22.0000   Brabham DC, 2009, PLAN THEOR, V8, P242
        75     11568                     22.0000   Benkler Yochai, 2006, WEALTH NETWORKS SOCI
        76      2644                     22.0000   Kahneman D, 2011, THINKING FAST SLOW
        77       628                     22.0000   Reynolds C.W., 1987, COMPUT, V21, P25, DOI [10.1145/37402.37406
        78       129                     22.0000   Majchrzak A, 2013, J STRATEGIC INF SYST, V22, P257
        79      2048                     22.0000   McPhail C., 1991, MYTH MADDING CROWD
        80     15300                     21.0000   von Ahn Luis, 2004, P SIGCHI C HUM FACT, P319
        81       454                     21.0000   von Hippel E., 2005, DEMOCRATIZING INNOVA
        82       209                     21.0000   Yaniv I, 2007, ORGAN BEHAV HUM DEC, V103, P104
        83     25335                     21.0000   Blei DM, 2003, J MACH LEARN RES, V3, P993
        84       177                     21.0000   DEGROOT MH, 1974, J AM STAT ASSOC, V69, P118
        85      2762                     21.0000   Belleflamme P, 2014, J BUS VENTURING, V29, P585
        86     10679                     21.0000   Chesbrough H. W., 2003, OPEN INNOVATION
        87      8749                     21.0000   Malone TW, 2010, MIT SLOAN MANAGE REV, V51, P21
        88      2173                     21.0000   Whitehill Jacob, 2009, ADV NEURAL INFORM PR, P2035
        89      2075                     21.0000   Reicher SD, 1996, EUR J SOC PSYCHOL, V26, P115
        90      4106                     21.0000   Cooper S, 2010, NATURE, V466, P756
        91      7414                     20.0000   SUNSTEIN C. R., 2006, INFOTOPIA MANY MINDS
        92      3697                     20.0000   Kerr NL, 2004, ANNU REV PSYCHOL, V55, P623
        93      1781                     20.0000   Girotra K, 2010, MANAGE SCI, V56, P591
        94       201                     20.0000   Page Scott E, 2008, DIFFERENCE POWER DIV
        95      3188                     20.0000   Guo B, 2015, ACM COMPUT SURV, V48
        96       188                     20.0000   Kittur A, 2008, CSCW: 2008 ACM CONFERENCE ON COMPUTER SUPPORTED COOPERATIVE WORK, CONFERENCE PROCEEDINGS, P37
        97      3003                     20.0000   Breiman L, 2001, MACH LEARN, V45, P5
        98      1415                     20.0000   King AJ, 2012, BIOL LETTERS, V8, P197
        99      2830                     20.0000   Bernstein Michael S, 2010, P 23 ANN ACM S US IN, P313
       100     21842                     20.0000   URAGUCHI S, 2011, J COMPUT SCI-NETH, V108, P20959
       101      2674                     20.0000   Boudreau KJ, 2013, HARVARD BUS REV, V91, P60
       102     10632                     20.0000   Salganik MJ, 2006, SCIENCE, V311, P854
       103       294                     20.0000   Bahrami B, 2010, SCIENCE, V329, P1081
       104      4179                     20.0000   Arrow KJ, 2008, SCIENCE, V320, P877
```
At first I decided to collect data up to 30 citations, but then decided to continue up to 20 recieved citations. 
## Extra data collection
Take the description of the work -- Google Scholar search -- WoS search by the title (if found - download the WoS description, if not - download from GS in RIS format/ RefMan.   

# Preliminary analysis - RUN 2
I realized we didn't need to use ISI names for files creation, and run WoS2Pajek again:    
```
*** WoS2Pajek 1.5 
by V. Batagelj, February 23, 2017 / March 23, 2007
WoS2Pajek parameters
WoS  dir:  C:\wos2pajek15 (1)
ML   dir:  c:\Python27\Lib\site-packages\MontyLingua-2.1\Python
Proj dir:  C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds
WoS file:  C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Crowds/savedrecs_all.txt
MaxNum  :  1000000
step    :  200
ISI name:  False
clean   :  True
keywords:  [True, True, True, False]
titles  :  True
index   :  False
*********************************
started: Sat Apr 10 00:15:29 2021
number of works      =  95884
number of authors    =  54987
number of journals   =  12232
number of keywords   =  7630
number of records    =  3025
number of duplicates =  4
clean WoS data  : clean.WoS
works + titles  : titles.csv

*** FILES:
year of publication partition: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\Year.clu
described / cited only partition: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\DC.clu
number of pages vector: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\NP.vec
citation network: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\Cite.net
works X journals network: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\WJ.net
works X keywords network: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\WK.net
works X authors  network: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\WA.net
finished: Sat Apr 10 00:19:35 2021
time used:  0:04:06.283000
***
```
Then I checked the most cited works in Cite.net (and actually, there were a lot of same works). We additionally collected the info on 62 WoS publications and 27 descriptions in RIS file format (RefMan from Google scholar).  
Unite WoS file:     
```
setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Crowds/Extra data/Collected data raw/WoS")
files <- dir()
files
if (is.element(el = "ExtraWoS.txt", set = files) == TRUE) file.remove("ExtraWoS.txt")
for (i in 1:length(files)){
  tmp <- readLines(files[i])
  cat(tmp, file = "ExtraWoS.txt", sep = "\n", append = TRUE)
}
```
Unite RiS file:    
```
setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Crowds/Extra data/Collected data raw/RIS")
files <- dir()
files
if (is.element(el = "ExtraRIS.txt", set = files) == TRUE) file.remove("ExtraRIS.txt")
for (i in 1:length(files)){
  tmp <- readLines(files[i])
  cat(tmp, file = "ExtraRIS.txt", sep = "\n", append = TRUE)
}
```
RIS to WoS format: 
```
ris <- readLines("ExtraRIS.txt")
T <- ris[nchar(ris)>0]
writeLines(T,"RISC.txt")

T <- gsub("^JO","SO",
          gsub("^AD","PI",
               gsub("^SP","BP",
                    gsub("^A1","AU",
                         gsub("^T1","TI",
                              gsub("^Y1","PY",
                                   gsub("^PB","PU",
                                        gsub("^KW","DE",
                                             gsub("^TY (\\S)(\\S*)","PT \\1",
                                                  gsub("  -","",ris[nchar(ris)>0]))))))))))

Encoding(T) <- "UTF-8"
writeLines(T,"ExtraRIS.WoS")
```
### Complete database
`savedrecs_all.txt` + `ExtraWoS.txt` + `ExtraRIS.WOS` (3024 + 62 + 27) 
WoS2Pajek: 
```
*** WoS2Pajek 1.5 
by V. Batagelj, February 23, 2017 / March 23, 2007

WoS2Pajek parameters
WoS  dir:  C:\wos2pajek15 (1)
ML   dir:  c:\Python27\Lib\site-packages\MontyLingua-2.1\Python
Proj dir:  C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\Run3
WoS file:  C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Crowds/Run3/all records.txt
MaxNum  :  1000000
step    :  200
ISI name:  False
clean   :  True
keywords:  [True, True, True, False]
titles  :  True
index   :  False
....
>>> End of processing of WoS file
number of works      =  97065
number of authors    =  55346
number of journals   =  12284
number of keywords   =  7668
number of records    =  3114
number of duplicates =  10
clean WoS data  : clean.WoS
works + titles  : titles.csv
*** FILES:
year of publication partition: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\Run3\Year.clu
described / cited only partition: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\Run3\DC.clu
number of pages vector: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\Run3\NP.vec
citation network: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\Run3\Cite.net
works X journals network: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\Run3\WJ.net
works X keywords network: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\Run3\WK.net
works X authors  network: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Crowds\Run3\WA.net
finished: Mon Apr 12 20:15:00 2021
time used:  0:04:24.524000
***
```   
`Cite.net` - Indegree (DC=0)   
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        19                    278.0000   SUROWIEC_J(2004):
         2       145                     67.0000   KITTUR_A(2008):
         3       348                     52.0000   HOWE_J(2006):
         4      6827                     34.0000   [ANONYMO(2012):
         5      3387                     34.0000   MALONE_T(2009):
         6      4026                     32.0000   [ANONYMO(2011):
         7       162                     30.0000   [ANONYMO(2017):
         8      5552                     28.0000   ARMSTRON_J(2001)30:417
         9     18336                     28.0000   LE_B(1895):
        10      2029                     27.0000   DAWID_P(1979)28:20
        11      6699                     27.0000   [ANONYMO(2016):
        12     12566                     27.0000   FRANKLIN_M(2011):
        13      6826                     25.0000   [ANONYMO(2015):
        14     20314                     25.0000   [ANONYMO(2010):
        15     17976                     25.0000   [ANONYMO(2013):
        16      4025                     24.0000   [ANONYMO(2014):
        17      2312                     24.0000   [ANONYMO(2018):
        18       560                     23.0000   REYNOLDS_C(1987)21:25
        19      6819                     22.0000   HASSNER_T(2012):1
        20      1658                     22.0000   AMABILE_T(1996):
        21       352                     22.0000   JEPPESEN_L(2006)17:45
        22      2034                     21.0000   KARGER_D(2011):
        23         1                     21.0000   ARIELY_D(2000)6:130
        24      2050                     21.0000   WHITEHIL_J(2009):2035
        25      7980                     20.0000   CHESBROU_H(2006):
        26      1439                     20.0000   SIMONS_A(2004)19:453
        27     21175                     20.0000   URAGUCHI_S(2011)108:20959
        28      4669                     20.0000   JANIS_I(1982):
        29     16568                     20.0000   JANIS_I(1972):
```
There are some papers in the list wich were included in RIS format, but still are not "seen" by WoS2Pajek as files with full description - probably, according to their info other short names were created for them. But it is RIS, anyway (no info on citations). It is also true for some books (but some books were not found in RIS even). So, lets's use the created networks in this iteration for the future analysis. 