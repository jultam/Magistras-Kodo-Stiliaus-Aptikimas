---
layout: default
title: Kodo vienodo stiliaus aptikimas
---

> <i>Darbo vadovas <b>asist. Šarūnas Packevičius</b></i>
>
> <i>Darbo vadovo el.pašto adresas <b>sarunas.packevicius@ktu.lt</b></i>
>
> <i>Užsakovas <b>asist. Šarūnas Packevičius</b></i>
>
> <i>Užsakovo įmonė <b>Kauno technologijos Universitetas</b></i>
>
> <i>Kūrėjas <b>Julius Tamašas</b></i>
>
> <i>Kūrėjo el.pašto adresas <b>jultam1@ktu.lt</b></i>

---
## Turinys
{: .no_toc }

1. TOC
{:toc}
---
## Anotacija
### Projekto kodo vieningo stiliaus aptikimas ir jo pastovumo tikrinimas
{: .no_toc }
Darbo tikslas yra sukurti įrankį, kuris analizuoja pateikiamo projekto kodą ir nustato ar visas kodas laikosi vienodo stiliaus. Galutinė sistema žino kaip identifikuoti stiliaus požymius ir pasitelkiant mašininio mokymosi algoritmais patikrina ar visi kodo požymiai yra vieningo stiliaus. Įrankio nauda yra tai, kad keliems žmonėms dirbant ant vieno projekto kyla rizika kad jie laikysis skirtingo stiliaus ir taisyklių rašant kodą, kas komplikuoja kodo interpretavimo procesą ir pasunkina bendradarbiavimą ir kodo taisymą. Šio projekto kuriamas įrankis sumažins minėtą riziką.

Kuriamas įrankis turi turėti grafinę sąsają. Naudotojas turi galėti pateikti savo kodą ir matyti įrankio pateiktas pastabas dėl kodo stiliaus skirtumų. Sistema turi naudoti mašininio mokymosi sprendimą identifikuojant kodo elemento stilių. Sistema turi turėti funkciją, kuri leistų naudotojui toliau mokyti modelį naujais duomenimis ir leistų naudotojui įkelti jau apmokytą modelį. Darbo metu tiriami kodo stiliai ir kaip jie skiriasi. Įrankis turi gebėti perskaityti kelis kodo failus vienu metu analizuojamo projekto aplanke. Skaičiavimo laikas analizuojant kodą turėtų neviršyti penkių minučių.
 
<b>Raktiniai žodžiai:</b> kodo stilius, stiliaus taisyklės, neuroninis tinklas, algoritmas, teksto analizė

---

### Detection of a Unified Code Style in a Project and Verification of its Consistency
{: .no_toc }

The aim of this project is to develop a tool that analyzes the source code of a given project and determines whether the code adheres to a unified code style. The created system identifies the characteristics of the code‘s style and verifies whether all code elements use the same style using machine learning algorithms. The tool‘s value comes from the risk that arises when multiple developers work on the same project, they may all use their own rules and styles when writing code. This complicates code interpretation, collaborative work and maintenance. This project‘s tool will mitigate that risk.

The tool must have a graphical user interface. The user must be able to submit their own code and see the tool‘s findings on the code style variations. The system must use a machine learning solution to identify the style of a code element. The system must have a function that allows the user to further train the model with new data and upload an already trained model. Work on the project includes investigating code styles and their differences. The tool must be able to read multiple code files at once from the subject project‘s folder during analysis. Calculation times for code analysis should not exceed five minutes.

<b>Keywords:</b> code style, style rules, neural network, algorithm, text analysis 

---
## I semestras
### T000M241 Tiriamasis projektas
#### Atsiskaitymų resursai
* (2026-09-16) [Kūrėjo CV](documents/Julius_Tamašas_CV_LT.pdf)
* (2026-10-14) [Projekto temos formuluotė](documents/tamašas_tema.docx)
* (2026-10-14) [IS duomenys](documents/tamašas_IS_duomenys.docx)
* (2026-11-25) [Literatūros analizė](documents/Julius_Tamašas_Analizė.pdf)

#### Literatūros šaltiniai
1. GÖKTÜRK, Mehmet ir Fatih KOÇ. Code Quality Analysis Engine with Codes Written in
Typescript. Türk Mühendislik Araştırma ve Eğitimi Dergisi, t. 1 (2022), nr. 1, p. 1–7. Prieiga per
internetą: https://dergipark.org.tr/en/pub/tmaed/article/1265380 [žiūrėta 2026-11-24].
2. TÓMASDÓTTIR, Kristín Fjóla; Mauricio ANICHE ir Arie VAN DEURSEN. Why and how
JavaScript developers use linters. 2017 32nd IEEE/ACM International Conference on Automated
Software Engineering (ASE), 2017. p. 578–589. Prieiga per internetą:
https://doi.org/10.1109/ASE.2017.8115668 [žiūrėta 2026-11-24].
3. KAYED, Amal. Improving Quality Assurance by Providing Robust Tools. 2023. Prieiga per
internetą: https://www.theseus.fi/handle/11111/273063 [žiūrėta 2026-11-24]
4. ALFAYEZ, Reem; Robert WINN; Wesam ALWEHAIBI; Elaine VENSON ir Barry BOEHM.
How SonarQube-identified technical debt is prioritized: An exploratory case study. Information and
Software Technology, t. 156 (2023), p. 107147. Prieiga per internetą:
https://doi.org/10.1016/j.infsof.2023.107147 [žiūrėta 2026-11-24].
5. CAMPBELL, G. Ann ir Patroklos P. PAPAPETROU. SonarQube in Action. 1st. Ed. USA:
Manning Publications Co., 2013. ISBN 978-1-61729-095-4
6. MARCILIO, Diego; Rodrigo BONIFÁCIO; Eduardo MONTEIRO; Edna CANEDO; Welder
LUZ ir kt. Are Static Analysis Violations Really Fixed? A Closer Look at Realistic Usage of
SonarQube. 2019 IEEE/ACM 27th International Conference on Program Comprehension (ICPC),
2019. p. 209–219. Prieiga per internetą: https://doi.org/10.1109/ICPC.2019.00040 [žiūrėta 2026-11-
24].
7. CUI, Han; Menglei XIE; Ting SU; Chengyu ZHANG ir Shin Hwei TAN. [s.l.]: arXiv, 2024.
arXiv:2408.13855 [cs.SE]. Prieiga per internetą: https://doi.org/10.48550/arXiv.2408.13855 [žiūrėta
2026-11-25]
8. LENARDUZZI, Valentina; Fabiano PECORELLI; Nyyti SAARIMAKI; Savanna LUJAN ir
Fabio PALOMBA. A critical comparison on six static analysis tools: Detection, agreement, and
precision. Journal of Systems and Software, t. 198 (2023), p. 111575. Prieiga per internetą:
https://doi.org/10.1016/j.jss.2022.111575 [žiūrėta 2026-11-25].
9. MINAEE, Shervin; Nal KALCHBRENNER; Erik CAMBRIA; Narjes NIKZAD; Meysam
CHENAGHLU ir kt. Deep Learning--based Text Classification: A Comprehensive Review. ACM
Computing Surveys (CSUR), t. 54 (2021), nr. 3, p. 62:1-62:40. Prieiga per internetą:
https://doi.org/10.1145/3439726 [žiūrėta 2026-11-15].
10. YANG, Yang; Zhilei WU; Yuexiang YANG; Shuangshuang LIAN; Fengjie GUO ir kt. A
Survey of Information Extraction Based on Deep Learning. Applied Sciences, t. 12 (2022), nr. 19,
p. 9691. Prieiga per internetą: https://doi.org/10.3390/app12199691 [žiūrėta 2026-11-11].
11. CONNEAU, Alexis; Holger SCHWENK; Loïc BARRAULT ir Yann LECUN. [s.l.]: arXiv,
2017. arXiv:1606.01781 [cs.CL]. Prieiga per internetą: https://doi.org/10.48550/arXiv.1606.01781
[žiūrėta 2026-11-21]
12. LI, Pengfei ir Kezhi MAO. Knowledge-oriented convolutional neural network for causal
relation extraction from natural language texts. Expert Systems with Applications, t. 115 (2019),
p. 512–523. Prieiga per internetą: https://doi.org/10.1016/j.eswa.2018.08.009 [žiūrėta 2026-11-21].
19
13. Classification of Image and Text Data Using Deep Learning-Based LSTM Model | IIETA.
Prieiga per internetą: https://doi.org/10.18280/ts.380625 [žiūrėta 2026-11-21]
14. KANDADI, Thirupathi ir G. SHANKARLINGAM. Rochester, NY: Social Science Research
Network, 2025. Prieiga per internetą: https://doi.org/10.2139/ssrn.5080605 [žiūrėta 2026-11-25]
15. MALASHIN, Ivan; Vadim TYNCHENKO; Andrei GANTIMUROV; Vladimir NELYUB ir
Aleksei BORODULIN. Applications of Long Short-Term Memory (LSTM) Networks in Polymeric
Sciences: A Review. Polymers, t. 16 (2024), nr. 18, p. 2607. Prieiga per internetą:
https://doi.org/10.3390/polym16182607 [žiūrėta 2026-11-25].
16. JIANG, Jyun-Yu; Mingyang ZHANG; Cheng LI; Michael BENDERSKY; Nadav GOLBANDI
ir kt. Semantic Text Matching for Long-Form Documents. The World Wide Web Conference, New
York, NY, USA: Association for Computing Machinery, 2019. p. 795–806. Prieiga per internetą:
https://doi.org/10.1145/3308558.3313707 [žiūrėta 2026-11-22].
17. WANG, Kunze; Yihao DING ir Soyeon Caren HAN. Graph neural networks for text
classification: a survey. Artificial Intelligence Review, t. 57 (2024), nr. 8, p. 190. Prieiga per
internetą: https://doi.org/10.1007/s10462-024-10808-0 [žiūrėta 2026-11-21].
18. AKANSHA, S. Over-squashing in Graph Neural Networks: A comprehensive survey.
Neurocomputing, t. 642 (2025), p. 130389. Prieiga per internetą:
https://doi.org/10.1016/j.neucom.2025.130389 [žiūrėta 2026-11-25].
19. ZHANG, Yijia; Hongfei LIN; Zhihao YANG; Jian WANG; Shaowu ZHANG ir kt. A hybrid
model based on neural networks for biomedical relation extraction. Journal of Biomedical
Informatics, t. 81 (2018), p. 83–92. Prieiga per internetą: https://doi.org/10.1016/j.jbi.2018.03.011
[žiūrėta 2026-11-21].
20. İÇÖZ, Büşra ir Göksel BIRICIK. Automated Code Review Using Large Language Models with
Symbolic Reasoning. 2025 9th International Symposium on Innovative Approaches in Smart
Technologies (ISAS), 2025. p. 1–5. Prieiga per internetą:
https://doi.org/10.1109/ISAS66241.2025.11101776 [žiūrėta 2026-11-11].
21. BEN SGHAIER, Oussama ir Houari SAHRAOUI. Improving the Learning of Code Review
Successive Tasks with Cross-Task Knowledge Distillation. Proceedings of the ACM on Software
Engineering, t. 1 (2024), nr. FSE, p. 49:1086-49:1106. Prieiga per internetą:
https://doi.org/10.1145/3643775 [žiūrėta 2026-11-11].
22. RAFFEL, Colin; Noam SHAZEER; Adam ROBERTS; Katherine LEE; Sharan NARANG ir kt.
[s.l.]: arXiv, 2023. arXiv:1910.10683 [cs.LG]. Prieiga per internetą:
https://doi.org/10.48550/arXiv.1910.10683 [žiūrėta 2026-11-22]
23. TUFANO, Rosalia; Simone MASIERO; Antonio MASTROPAOLO; Luca PASCARELLA;
Denys POSHYVANYK ir kt. Using pre-trained models to boost code review automation.
Proceedings of the 44th International Conference on Software Engineering, New York, NY, USA:
Association for Computing Machinery, 2022. p. 2291–2302. Prieiga per internetą:
https://doi.org/10.1145/3510003.3510621 [žiūrėta 2026-11-11].
24. GUO, Mandy; Joshua AINSLIE; David UTHUS; Santiago ONTANON; Jianmo NI ir kt. [s.l.]:
arXiv, 2022. arXiv:2112.07916 [cs.CL]. Prieiga per internetą:
https://doi.org/10.48550/arXiv.2112.07916 [žiūrėta 2026-11-22]
20
25. KIRK, Diana; Andrew LUXTON-REILLY ir Ewan TEMPERO. A Literature-Informed Model
for Code Style Principles to Support Teachers of Text-Based Programming. Proceedings of the 26th
Australasian Computing Education Conference, Sydney NSW Australia: ACM, 2024. p. 134–143.
Prieiga per internetą: https://doi.org/10.1145/3636243.3636258 [žiūrėta 2026-11-10].
26. BÖRSTLER, Jürgen; Harald STÖRRLE; Daniel TOLL; Jelle VAN ASSEMA; Rodrigo
DURAN ir kt. „I know it when I see it“ Perceptions of Code Quality: ITiCSE ’17 Working Group
Report. Proceedings of the 2017 ITiCSE Conference on Working Group Reports, New York, NY,
USA: Association for Computing Machinery, 2018. p. 70–85. Prieiga per internetą:
https://doi.org/10.1145/3174781.3174785 [žiūrėta 2026-11-23].
27. STEGEMAN, Martijn; Erik BARENDSEN ir Sjaak SMETSERS. Towards an empirically
validated model for assessment of code quality. Proceedings of the 14th Koli Calling International
Conference on Computing Education Research, New York, NY, USA: Association for Computing
Machinery, 2014. p. 99–108. Prieiga per internetą: https://doi.org/10.1145/2674683.2674702
[žiūrėta 2026-11-23].
28. KIRK, Diana; Andrew LUXTON-REILLY ir Ewan TEMPERO. CSM: A Code Style Model for
Computing Educators. ACM Transactions on Computing Education, t. 25 (2025), nr. 1, p. 1–39.
Prieiga per internetą: https://doi.org/10.1145/3716861 [žiūrėta 2026-11-10].
29. KIRK, Diana; Andrew LUXTON-REILLY ir Ewan TEMPERO. Code Style != Code Quality.
Proceedings of the 2024 on ACM Virtual Global Computing Education Conference V. 1, Virtual
Event NC USA: ACM, 2024. p. 267–270. Prieiga per internetą:
https://doi.org/10.1145/3649165.3703621 [žiūrėta 2026-11-10].
30. DE RUVO, Giuseppe; Ewan TEMPERO; Andrew LUXTON-REILLY; Gerard B. ROWE ir
Nasser GIACAMAN. Understanding semantic style by analysing student code. Proceedings of the
20th Australasian Computing Education Conference, New York, NY, USA: Association for
Computing Machinery, 2018. p. 73–82. Prieiga per internetą:
https://doi.org/10.1145/3160489.3160500 [žiūrėta 2026-11-23].
31. KUPARI, Alvari; Nasser GIACAMAN ir Valerio TERRAGNI. Adoption and Evolution of
Code Style and Best Programming Practices in Open-Source Projects. 2025 IEEE International
Conference on Software Maintenance and Evolution (ICSME), Auckland, New Zealand: IEEE,
2025. p. 187–198. Prieiga per internetą: https://doi.org/10.1109/ICSME64153.2025.00026 [žiūrėta
2026-11-10].
32. SILVA, Davi Bernardo; Deborah Ribeiro CARVALHO ir Carlos N. SILLA. A Clustering-
Based Computational Model to Group Students With Similar Programming Skills From Automatic
Source Code Analysis Using Novel Features. IEEE Transactions on Learning Technologies, t. 17
(2024), p. 428–444. Prieiga per internetą: https://doi.org/10.1109/TLT.2023.3273926 [žiūrėta 2026-
11-10].
33. PAIVA, José Carlos; José Paulo LEAL ir Álvaro FIGUEIRA. Clustering source code from
automated assessment of programming assignments. International Journal of Data Science and
Analytics, t. 20 (2025), nr. 2, p. 1581–1592. Prieiga per internetą: https://doi.org/10.1007/s41060-
024-00554-5 [žiūrėta 2026-11-10].
34. BALLA, Stefano; Maurizio GABBRIELLI ir Stefano ZACCHIROLI. Code stylometry vs
formatting and minification. PeerJ Computer Science, t. 10 (2024), p. e2142. Prieiga per internetą:
https://doi.org/10.7717/peerj-cs.2142 [žiūrėta 2026-11-10].
21
35. PARK, Shinwoo; Hyundong JIN; Jeong-won CHA ir Yo-Sub HAN. Detecting code
paraphrased by large language models using coding style features. Engineering Applications of
Artificial Intelligence, t. 162 (2025), p. 112454. Prieiga per internetą:
https://doi.org/10.1016/j.engappai.2025.112454 [žiūrėta 2026-11-10].

---
## II semestras

---
## III semestras

---
## IV semestras

