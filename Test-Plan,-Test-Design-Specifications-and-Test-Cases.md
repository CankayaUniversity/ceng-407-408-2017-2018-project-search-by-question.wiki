<p style="text-align: center;"><strong><span style="font-size: 16.0pt;">ÇANKAYA UNIVERSITY</span></strong></p>
<p style="text-align: center;"><strong><span style="font-size: 16.0pt;">FACULTY OF ENGINEERING</span></strong></p>
<p style="text-align: center;"><strong><span style="font-size: 16.0pt;">COMPUTER ENGINEERING DEPARTMENT</span></strong></p>
<p style="text-align: center;"><strong>&nbsp;</strong></p>
<p style="text-align: center;"><strong><span style="font-size: 18.0pt;">Test Plan, Test Design Specifications and Test Cases</span></strong></p>

<p style="text-align: center;"><strong>Version 1</strong></p>
<p style="text-align: center;"><strong>&nbsp;</strong></p>
<p style="text-align: center;"><strong><span style="font-size: 18.0pt;">CENG 408</span></strong></p>
<p style="text-align: center;">Innovative System Design and Development II</p>
<p style="text-align: center;"><strong><span style="font-size: 18.0pt;">&nbsp;</span></strong></p>
<p style="text-align: center;"><strong><span style="font-size: 18.0pt;">SEARCH BY QUESTION SYSTEM</span></strong></p>
<p style="text-align: center;"><strong><span style="font-size: 14.0pt;">&nbsp;</span></strong></p>
<p><em><span style="color: red;">Mehmet ŞEREFOĞLU - 201611688 </span></em></p>
<p style="text-align: center;"><em><span style="color: red;">Koray Seyfullah DANIŞMA - 201511409</span></em></p>
<p style="margin-left: 177.0pt;"><em><span style="color: red;">Ali Dorukhan KARAKAYA - 201311027</span></em></p>
<h4>Asst.Prof Engin DEMİR</h4>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;</p>
<p><em><span style="font-size: 12.0pt; font-family: 'Times New Roman',serif; color: red;">&nbsp;</span></em></p>
<hr>
<p style="text-align: center;"><span style="font-size: 18.0pt;">Table of Contents</span></p>
<p style="text-align: center;"><span style="font-size: 18.0pt;">&nbsp;</span></p>
<ol>
<li style="tab-stops: 24.0pt right dotted 509.75pt;"><a href="#_Toc508907671"> <span style="font-family: 'Arial',sans-serif;">INTRODUCTION</span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;"> </span></a></li>
</ol>
<p style="tab-stops: 44.0pt right dotted 509.75pt;"><a href="#_Toc508907672">1.1<span style="font-family: 'Calibri',sans-serif; color: windowtext; text-decoration: none; text-underline: none;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span>Version Control <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">1</span></a></p>
<p style="tab-stops: 44.0pt right dotted 509.75pt;"><a href="#_Toc508907673">1.2<span style="font-family: 'Calibri',sans-serif; color: windowtext; text-decoration: none; text-underline: none;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span>Overview<span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">.. </span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">1</span></a></p>
<p style="tab-stops: 44.0pt right dotted 509.75pt;"><a href="#_Toc508907674">1.3<span style="font-family: 'Calibri',sans-serif; color: windowtext; text-decoration: none; text-underline: none;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span>Scope<span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">. </span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">1</span></a></p>
<p style="tab-stops: 44.0pt right dotted 509.75pt;"><a href="#_Toc508907675">1.4<span style="font-family: 'Calibri',sans-serif; color: windowtext; text-decoration: none; text-underline: none;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span>Terminology<span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">. </span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">1</span></a></p>
<ol start="2">
<li style="tab-stops: 24.0pt right dotted 509.75pt;"><a href="#_Toc508907676"> <span style="font-family: 'Arial',sans-serif;">FEATURES TO BE TESTED</span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">.. </span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">1</span></a></li>
</ol>
<p style="tab-stops: 44.0pt right dotted 509.75pt;"><a href="#_Toc508907677">2.1<span style="font-family: 'Calibri',sans-serif; color: windowtext; text-decoration: none; text-underline: none;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span>Graphical Users Interface (GUI) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">1</span></a></p>
<p style="tab-stops: 44.0pt right dotted 509.75pt;"><a href="#_Toc508907678">2.2<span style="font-family: 'Calibri',sans-serif; color: windowtext; text-decoration: none; text-underline: none;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span>Frontend Design (FD) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">1</span></a></p>
<p style="tab-stops: 44.0pt right dotted 509.75pt;"><a href="#_Toc508907679">2.3<span style="font-family: 'Calibri',sans-serif; color: windowtext; text-decoration: none; text-underline: none;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span>Backend Services(BS) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">2</span></a></p>
<ol start="3">
<li style="tab-stops: 24.0pt right dotted 509.75pt;"><a href="#_Toc508907680"> <span style="font-family: 'Arial',sans-serif;">FEATURES NOT TO BE TESTED</span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">.. </span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">2</span></a></li>
<li style="tab-stops: 24.0pt right dotted 509.75pt;"><a href="#_Toc508907681"> <span style="font-family: 'Arial',sans-serif;">ITEM PASS/FAIL CRITERIA</span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">.. </span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">2</span></a></li>
</ol>
<p style="tab-stops: 44.0pt right dotted 509.75pt;"><a href="#_Toc508907682">4.1<span style="font-family: 'Calibri',sans-serif; color: windowtext; text-decoration: none; text-underline: none;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span>Pass Criteria<span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">. </span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">2</span></a></p>
<p style="tab-stops: 44.0pt right dotted 509.75pt;"><a href="#_Toc508907683">4.2<span style="font-family: 'Calibri',sans-serif; color: windowtext; text-decoration: none; text-underline: none;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span>Exit Criteria<span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">. </span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">2</span></a></p>
<ol start="5">
<li style="tab-stops: 24.0pt right dotted 509.75pt;"><a href="#_Toc508907684"> <span style="font-family: 'Arial',sans-serif;">TEST DESIGN SPECIFICATIONS</span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">.. </span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">3</span></a></li>
</ol>
<p style="tab-stops: 44.0pt right dotted 509.75pt;"><a href="#_Toc508907685">5.1<span style="font-family: 'Calibri',sans-serif; color: windowtext; text-decoration: none; text-underline: none;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span>Sub features to be tested<span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">. </span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">3</span></a></p>
<p style="tab-stops: right dotted 509.75pt;"><a href="#_Toc508907686">5.1.1 Question Search Button (GUI.QSB) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">3</span></a></p>
<p style="tab-stops: right dotted 509.75pt;"><a href="#_Toc508907687">5.1.2 Virtual Keyboard Button (GUI.VKB) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">3</span></a></p>
<p style="tab-stops: right dotted 509.75pt;"><a href="#_Toc508907688">5.1.3 Go to Source of Document(GUI.GSD) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">3</span></a></p>
<p style="tab-stops: right dotted 509.75pt;"><a href="#_Toc508907689">5.1.4 Find All Related Documents(GUI.FARD) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">3</span></a></p>
<p style="tab-stops: right dotted 509.75pt;"><a href="#_Toc508907690">5.1.5 Question Input Area (GUI.QIA) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">3</span></a></p>
<p style="tab-stops: right dotted 509.75pt;"><a href="#_Toc508907691">5.1.6 Answer Sharing Buttons (GUI.ASB) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">3</span></a></p>
<p style="tab-stops: right dotted 509.75pt;"><a href="#_Toc508907692">5.1.7 Copy Answer Button(GUI.CAB) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">3</span></a></p>
<p style="tab-stops: right dotted 509.75pt;"><a href="#_Toc508907693">5.1.8 Spell Checker Plugin(GUI.SCP) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">3</span></a></p>
<p style="tab-stops: right dotted 509.75pt;"><a href="#_Toc508907694">5.1.9 Alert Container Component(GUI.ACC) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">3</span></a></p>
<p style="tab-stops: right dotted 509.75pt;"><a href="#_Toc508907695">5.1.10 Responsive Design(FD.RD) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">3</span></a></p>
<p style="tab-stops: right dotted 509.75pt;"><a href="#_Toc508907696">5.1.11 Logo(FD.L) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">3</span></a></p>
<p style="tab-stops: right dotted 509.75pt;"><a href="#_Toc508907697">5.1.12 Correctness of Given Questions(BS.CGQ) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">3</span></a></p>
<p style="tab-stops: right dotted 509.75pt;"><a href="#_Toc508907698">5.1.13 Web Services Connections(BS.WSC) <span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">3</span></a></p>
<p style="tab-stops: 44.0pt right dotted 509.75pt;"><a href="#_Toc508907699">5.2<span style="font-family: 'Calibri',sans-serif; color: windowtext; text-decoration: none; text-underline: none;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span>Test Cases<span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">. </span><span style="color: windowtext; display: none; text-decoration: none; text-underline: none;">4</span></a></p>
<p style="text-align: center;"><span style="font-size: 14.0pt;">&nbsp;</span></p>
<p><span style="font-size: 14.0pt; font-family: 'Times New Roman',serif;">&nbsp;</span></p>
<p>6. Correctness and Performance Test Test</p>
<h1><a name="_Toc508907671"></a><span style="font-family: 'Arial',sans-serif;">1.<span style="font: 7.0pt 'Times New Roman';">&nbsp;</span></span><span style="font-family: 'Arial',sans-serif;">INTRODUCTION</span></h1>

<h2><a name="_Toc508907672"></a>1.1 <span style="font: 7.0pt 'Times New Roman';">&nbsp;&nbsp; </span>Version Control</h2>

<table style="border-collapse: collapse; border: none;">
<tbody>
<tr>
<td style="width: 85.4pt; border: solid windowtext 1.0pt; padding: 0cm 5.4pt 0cm 5.4pt;" width="114">
<p style="text-align: center;"><strong>Version No</strong></p>

</td>
<td style="width: 305.0pt; border: solid windowtext 1.0pt; border-left: none; padding: 0cm 5.4pt 0cm 5.4pt;" width="407">
<p style="text-align: center;"><strong>Description of Changes</strong></p>
</td>
<td style="width: 93.15pt; border: solid windowtext 1.0pt; border-left: none; padding: 0cm 5.4pt 0cm 5.4pt;" width="124">
<p style="text-align: center;"><strong>Date</strong></p>

</td>
</tr>
<tr>
<td style="width: 85.4pt; border: solid windowtext 1.0pt; border-top: none; padding: 0cm 5.4pt 0cm 5.4pt;" width="114">
<p style="text-align: center;">1.0</p>
</td>
<td style="width: 305.0pt; border-top: none; border-left: none; border-bottom: solid windowtext 1.0pt; border-right: solid windowtext 1.0pt; padding: 0cm 5.4pt 0cm 5.4pt;" width="407">
<p>First Version</p>
</td>
<td style="width: 93.15pt; border-top: none; border-left: none; border-bottom: solid windowtext 1.0pt; border-right: solid windowtext 1.0pt; padding: 0cm 5.4pt 0cm 5.4pt;" width="124">
<p>Mar 27, 2010</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h2><a name="_Toc508907673"></a>1.2 <span style="font: 7.0pt 'Times New Roman';">&nbsp;&nbsp; </span>Overview</h2>
<p style="text-autospace: none;"><span style="font-family: Times-Roman;">The Search By Question will test the system whether it gives the right answer to the users&rsquo;s question.</span></p>
<p style="text-autospace: none;"><span style="font-family: Times-Roman;">&nbsp;</span></p>
<h2><a name="_Toc508907674"></a>1.3 <span style="font: 7.0pt 'Times New Roman';">&nbsp;&nbsp; </span>Scope</h2>
<p>&nbsp;This document&nbsp; explains the about of features that will test the criteria.The document shows pass/fail criteria to test and some terminology.</p>
<h2><a name="_Toc508907675"></a>1.4 <span style="font: 7.0pt 'Times New Roman';">&nbsp;&nbsp; </span>Terminology</h2>
<p>&nbsp;</p>
<table style="border-collapse: collapse; border: none;">
<thead>
<tr style="page-break-inside: avoid; height: 17.5pt;">
<td style="width: 122.4pt; border-top: double 1.5pt; border-left: double 1.5pt; border-bottom: solid 1.0pt; border-right: solid 1.0pt; border-color: windowtext; background: #BFBFBF; padding: 0cm 5.4pt 0cm 5.4pt; height: 17.5pt;" width="163">
<p style="line-height: 150%; margin: 5.0pt 0cm 5.0pt 0cm;"><strong><span style="font-size: 12.0pt; line-height: 150%;">Acronym</span></strong></p>
</td>
<td style="width: 320.4pt; border-top: double windowtext 1.5pt; border-left: none; border-bottom: solid windowtext 1.0pt; border-right: double windowtext 1.5pt; background: #BFBFBF; padding: 0cm 5.4pt 0cm 5.4pt; height: 17.5pt;" width="427">
<p style="line-height: 150%; margin: 5.0pt 0cm 5.0pt 0cm;"><strong><span style="font-size: 12.0pt; line-height: 150%; layout-grid-mode: line;">Definition</span></strong></p>
</td>
</tr>
</thead>
<tbody>
<tr style="page-break-inside: avoid;">
<td style="width: 122.4pt; border-top: none; border-left: double windowtext 1.5pt; border-bottom: solid windowtext 1.0pt; border-right: solid windowtext 1.0pt; padding: 0cm 5.4pt 0cm 5.4pt;" width="163">
<p style="line-height: 150%; margin: 5.0pt 0cm 5.0pt 0cm;"><span style="layout-grid-mode: line;">SBQ</span></p>
</td>
<td style="width: 320.4pt; border-top: none; border-left: none; border-bottom: solid windowtext 1.0pt; border-right: double windowtext 1.5pt; padding: 0cm 5.4pt 0cm 5.4pt;" width="427">
<p style="line-height: 150%; margin: 5.0pt 0cm 5.0pt 0cm;">Search by Question</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 122.4pt; border-top: none; border-left: double windowtext 1.5pt; border-bottom: solid windowtext 1.0pt; border-right: solid windowtext 1.0pt; padding: 0cm 5.4pt 0cm 5.4pt;" width="163">
<p style="line-height: 150%; margin: 5.0pt 0cm 5.0pt 0cm;"><span style="layout-grid-mode: line;">GUI</span></p>
</td>
<td style="width: 320.4pt; border-top: none; border-left: none; border-bottom: solid windowtext 1.0pt; border-right: double windowtext 1.5pt; padding: 0cm 5.4pt 0cm 5.4pt;" width="427">
<p style="line-height: 150%; margin: 5.0pt 0cm 5.0pt 0cm;"><span style="color: #24292e; background: #F6F8FA;">Graphical Users Interface</span></p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 122.4pt; border-top: none; border-left: double windowtext 1.5pt; border-bottom: solid windowtext 1.0pt; border-right: solid windowtext 1.0pt; padding: 0cm 5.4pt 0cm 5.4pt;" width="163">
<p style="line-height: 150%; margin: 5.0pt 0cm 5.0pt 0cm;"><span style="layout-grid-mode: line;">BS</span></p>
</td>
<td style="width: 320.4pt; border-top: none; border-left: none; border-bottom: solid windowtext 1.0pt; border-right: double windowtext 1.5pt; padding: 0cm 5.4pt 0cm 5.4pt;" width="427">
<p style="line-height: 150%; margin: 5.0pt 0cm 5.0pt 0cm;"><span style="layout-grid-mode: line;">Backend Services</span></p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 122.4pt; border-top: none; border-left: double windowtext 1.5pt; border-bottom: double windowtext 1.5pt; border-right: solid windowtext 1.0pt; padding: 0cm 5.4pt 0cm 5.4pt;" width="163">
<p style="line-height: 150%; margin: 5.0pt 0cm 5.0pt 0cm;"><span style="layout-grid-mode: line;">FED</span></p>
</td>
<td style="width: 320.4pt; border-top: none; border-left: none; border-bottom: double windowtext 1.5pt; border-right: double windowtext 1.5pt; padding: 0cm 5.4pt 0cm 5.4pt;" width="427">
<p style="line-height: 150%; margin: 5.0pt 0cm 5.0pt 0cm;">Frontend Design</p>
</td>
</tr>
</tbody>
</table>
<h1 style="text-indent: 0cm; tab-stops: 36.0pt;"><span style="font-family: 'Arial',sans-serif;">&nbsp;</span></h1>
<p style="line-height: 150%; tab-stops: 14.2pt; text-autospace: none; margin: 5.0pt 0cm 5.0pt 0cm;"><span style="layout-grid-mode: line;">&nbsp;</span></p>
<h1><a name="_Toc508907676"></a><span style="font-family: 'Arial',sans-serif;">2.<span style="font: 7.0pt 'Times New Roman';">&nbsp; </span></span><span style="font-family: 'Arial',sans-serif;">FEATURES TO BE TESTED</span></h1>
<p>This section lists and gives a brief description of all the major features to be tested.&nbsp; For each major feature there will be a Test Design Specification added at the end of this document.</p>
<h2><a name="_Toc508907677"></a>2.1 <span style="font: 7.0pt 'Times New Roman';">&nbsp;&nbsp; </span>Graphical User Interface (GUI)</h2>
<p style="margin-left: 28.9pt;">GUI contains all component and extensions. This feature will test that all components and extensions are installed and working.</p>
<p><span style="font-size: 14.0pt; font-family: 'Arial',sans-serif;">&nbsp;</span></p>
<h2><a name="_Toc508907678"></a>2.2 <span style="font: 7.0pt 'Times New Roman';">&nbsp;&nbsp; </span>Frontend Design (FD)</h2>
<p style="margin-left: 28.9pt;">The Search By Question interface&nbsp; will be suitable for all devices (for example : pc,smart phones,iPad).</p>
<p style="margin-left: 28.9pt;">&nbsp;</p>
<h2><a name="_Toc508907679"></a>2.3 <span style="font: 7.0pt 'Times New Roman';">&nbsp;&nbsp; </span>Backend Services(BS)</h2>
<p style="text-indent: 1.0cm;">This feature will test all services and connections are working.</p>
<p style="text-indent: 1.0cm;">&nbsp;</p>
<h1><a name="_Toc508907680"></a><span style="font-family: 'Arial',sans-serif;">3.<span style="font: 7.0pt 'Times New Roman';">&nbsp;</span></span><span style="font-family: 'Arial',sans-serif;">FEATURES NOT TO BE TESTED</span></h1>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; There is nothing.</p>
<p style="text-autospace: none;"><span style="font-family: Times-Roman; color: red;">&nbsp;</span></p>
<h1><a name="_Toc508907681"></a><span style="font-family: 'Arial',sans-serif;">4.<span style="font: 7.0pt 'Times New Roman';">&nbsp;</span></span><span style="font-family: 'Arial',sans-serif;">ITEM PASS/FAIL CRITERIA</span></h1>
<h2 style="tab-stops: list 28.9pt;"><a name="_Toc508907682"></a>4.1 <span style="font: 7.0pt 'Times New Roman';">&nbsp;&nbsp; </span>Pass Criteria</h2>
<p style="text-autospace: none;"><span style="font-family: Times-Roman;">All tests must be completed before the presentation of the project. 100% of the determined features in SRS, SDD and Work Plan Goals document should be implemented.</span></p>
<h2 style="tab-stops: list 28.9pt;"><a name="_Toc508907683"></a><a name="_Toc262223609"></a>4.2 <span style="font: 7.0pt 'Times New Roman';">&nbsp;&nbsp; </span>Exit Criteria</h2>
<ul>
<li style="text-indent: -18.0pt; text-autospace: none;">100% of the test cases are executed</li>
<li style="text-indent: -18.0pt; text-autospace: none;">70% of correctness of given answer by system</li>
</ul>
<p><strong><span style="font-size: 16.0pt; font-family: Times-Roman;">&nbsp;</span></strong></p>
<h1><a name="_Toc508907684"></a><span style="font-family: 'Arial',sans-serif;">5.<span style="font: 7.0pt 'Times New Roman';">&nbsp; </span></span><span style="font-family: 'Arial',sans-serif;">TEST DESIGN SPECIFICATIONS</span></h1>
<h2><a name="_Toc508907685"></a>5.1 <span style="font: 7.0pt 'Times New Roman';">&nbsp;&nbsp; </span>Sub features to be tested</h2>
<h3><a name="_Toc508907686"></a><span style="font-size: 12.0pt; color: black;">5.1.1 </span>Question Search Button (GUI.QSB)</h3>
<p style="margin-left: 43.1pt;">This button uses for searching question answers on system.</p>
<h3><a name="_Toc508907687"></a><span style="font-size: 12.0pt; color: black;">5.1.2 </span>Virtual Keyboard Button (GUI.VKB)</h3>
<p style="margin-left: 43.1pt;">When users are needed, they use this tool. &nbsp;It is optional, if users don&rsquo;t have any keyboard, users can use.</p>
<h3><span style="font-size: 12.0pt; color: black;">5.1.3 </span>&nbsp;<a name="_Toc508907688"></a>Go to Source of Document(GUI.GSD)</h3>
<p style="margin-left: 43.1pt;">It shows related document with founded answer.</p>
<h3><a name="_Toc508907689"></a><span style="font-size: 12.0pt; color: black;">5.1.4 </span>Find All Related Documents(GUI.FARD)</h3>
<p style="margin-left: 43.1pt;">It shows all related documents with founded answer.</p>
<h3><a name="_Toc508907690"></a><span style="font-size: 12.0pt; color: black;">5.1.5 </span>Question Input Area (GUI.QIA)</h3>
<p style="margin-left: 43.1pt;">This area is designed for users to write questions. Lengt of query of this section is 160.</p>
<h3><a name="_Toc508907691"></a><span style="font-size: 12.0pt; color: black;">5.1.6 </span>Answer Sharing Buttons (GUI.ASB)</h3>
<p style="margin-left: 43.1pt;">When users get the answer, if they wants to share answer then they can use.</p>
<h3><a name="_Toc508907692"></a><span style="font-size: 12.0pt; color: black;">5.1.7 </span>Copy Answer Button(GUI.CAB)</h3>
<p style="margin-left: 35.95pt;">Users need to copy their answer anywhere. It is ease to users.</p>
<h3><a name="_Toc508907693"></a><span style="font-size: 12.0pt; color: black;">5.1.8 </span>Spell Checker Plugin(GUI.SCP)</h3>
<p style="margin-left: 35.95pt;">This plugin is designed to show typing errors to the users.</p>
<h3><a name="_Toc508907694"></a><span style="font-size: 12.0pt; color: black;">5.1.9 </span>Alert Container Component(GUI.ACC)</h3>
<p style="margin-left: 35.95pt;">This plugin is designed to show the users the errors and warnings that occur.</p>
<h3><a name="_Toc508907695"></a><span style="font-size: 12.0pt; color: black;">5.1.10 </span>Responsive Design(FD.RD)</h3>
<p style="margin-left: 28.9pt;">The Search By Question interface&nbsp; will be suitable for all devices (for example : pc,smart phones,iPad)</p>
<h3><a name="_Toc508907696"></a><span style="font-size: 12.0pt; color: black;">5.1.11 </span>Logo(FD.L)</h3>
<p style="margin-left: 28.9pt;">Logo will located on middle of screen. It will check logo is shown.</p>
<h3><a name="_Toc508907697"></a><span style="font-size: 12.0pt; color: black;">5.1.12 </span>Correctness of Given Questions(BS.CGQ)</h3>
<p style="margin-left: 28.9pt;">When users enter the questions that require the factiod answer,we will test this answer&rsquo;s correctness.</p>
<h3><a name="_Toc508907698"></a><span style="font-size: 12.0pt; color: black;">5.1.13 </span>Web Services Connections(BS.WSC)</h3>
<p style="margin-left: 28.9pt; text-indent: 7.05pt;">&nbsp; It is the section where the system checks whether it connects to the cloud servers.</p>
<p style="margin-left: 28.9pt; text-indent: 7.05pt;">&nbsp;</p>
<p style="margin-left: 28.9pt; text-indent: 7.05pt;">&nbsp;</p>
<h2><a name="_Toc508907699"></a>5.2 <span style="font: 7.0pt 'Times New Roman';">&nbsp;&nbsp; </span>Test Cases</h2>
<p>&nbsp;</p>
<table style="width: 525.0pt; background: white; border-collapse: collapse;" width="700">
<thead>
<tr>
<td style="border: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">TC_ID</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Requirements</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Priority</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Scenario Description</span></strong></p>
</td>
</tr>
</thead>
<tbody>
<tr>
<td style="border: solid #DFE2E5 1.0pt; border-top: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;">GUI.QSB</p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">5.1.1</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">H</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">Click &ldquo;Search&rdquo; button. After clicking, question will send to SBQ backend services and application redirects results page.</span></p>
</td>
</tr>
</tbody>
</table>
<p><span style="display: none;">&nbsp;</span></p>
<table style="width: 525.0pt; background: white; border-collapse: collapse;" width="700">
<thead>
<tr>
<td style="border: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">TC ID</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Requirements</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Priority</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Scenario Description</span></strong></p>
</td>
</tr>
</thead>
<tbody>
<tr>
<td style="border: solid #DFE2E5 1.0pt; border-top: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;">GUI.VKB</p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">5.1.2</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">L</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">Select &ldquo;VK&rdquo; button. After selecting, application will show virtual keyboard.</span></p>
</td>
</tr>
</tbody>
</table>
<p><span style="display: none;">&nbsp;</span></p>
<table style="width: 525.0pt; background: white; border-collapse: collapse;" width="700">
<thead>
<tr>
<td style="border: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">TC ID</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Requirements</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Priority</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Scenario Description</span></strong></p>
</td>
</tr>
</thead>
<tbody>
<tr>
<td style="border: solid #DFE2E5 1.0pt; border-top: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;">GUI.GSD</p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">5.1.3</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">H</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">Select &ldquo;</span>Go to Source of Document<span style="font-family: Helvetica; color: #24292e;">&rdquo; button from result page. After selecting, application redirects users to datasets page and list 1 result.</span></p>
</td>
</tr>
</tbody>
</table>
<p><span style="display: none;">&nbsp;</span></p>
<table style="background: white; border-collapse: collapse;" width="700">
<thead>
<tr>
<td style="width: 75.85pt; border: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;" width="101">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">TC ID</span></strong></p>
</td>
<td style="width: 100.95pt; border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;" width="135">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Requirements</span></strong></p>
</td>
<td style="width: 60.15pt; border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;" width="80">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Priority</span></strong></p>
</td>
<td style="width: 288.05pt; border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;" width="384">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Scenario Description</span></strong></p>
</td>
</tr>
</thead>
<tbody>
<tr>
<td style="width: 75.85pt; border: solid #DFE2E5 1.0pt; border-top: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;" width="101">
<p style="margin-bottom: 12.0pt;">GUI.FARD</p>
</td>
<td style="width: 100.95pt; border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;" width="135">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">5.1.4</span></p>
</td>
<td style="width: 60.15pt; border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;" width="80">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">H</span></p>
</td>
<td style="width: 288.05pt; border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;" width="384">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">Select &ldquo;</span>Find All Related Documents<span style="font-family: Helvetica; color: #24292e;">&rdquo; button from result page. After selecting, application redirects users to datasets page and list all related esults.</span></p>
</td>
</tr>
</tbody>
</table>
<p><span style="display: none;">&nbsp;</span></p>
<table style="width: 525.0pt; background: white; border-collapse: collapse;" width="700">
<thead>
<tr>
<td style="border: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">TC ID</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Requirements</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Priority</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Scenario Description</span></strong></p>
</td>
</tr>
</thead>
<tbody>
<tr>
<td style="border: solid #DFE2E5 1.0pt; border-top: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;">GUI.QIA</p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">5.1.5</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">H</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">It is text are for store question. Length of query is 160.</span></p>
</td>
</tr>
</tbody>
</table>
<p><span style="display: none;">&nbsp;</span></p>
<table style="width: 525.0pt; background: white; border-collapse: collapse;" width="700">
<thead>
<tr>
<td style="border: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">TC ID</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Requirements</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Priority</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Scenario Description</span></strong></p>
</td>
</tr>
</thead>
<tbody>
<tr>
<td style="border: solid #DFE2E5 1.0pt; border-top: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;">GUI.ASB</p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">5.1.6</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">L</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">Select 1 social media app for share from share area. After selecting, system will open a popup with choosen social app.</span></p>
</td>
</tr>
</tbody>
</table>
<p><span style="display: none;">&nbsp;</span></p>
<table style="width: 525.0pt; background: white; border-collapse: collapse;" width="700">
<thead>
<tr>
<td style="border: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">TC ID</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Requirements</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Priority</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Scenario Description</span></strong></p>
</td>
</tr>
</thead>
<tbody>
<tr>
<td style="border: solid #DFE2E5 1.0pt; border-top: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;">GUI.CAB</p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">5.1.7</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">L</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">Select &ldquo;</span>Copy Button<span style="font-family: Helvetica; color: #24292e;">&rdquo; button from result page. After selecting, application will copy answer to clipboard.</span></p>
</td>
</tr>
</tbody>
</table>
<p><span style="display: none;">&nbsp;</span></p>
<table style="width: 525.0pt; background: white; border-collapse: collapse;" width="700">
<thead>
<tr>
<td style="border: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">TC ID</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Requirements</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Priority</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Scenario Description</span></strong></p>
</td>
</tr>
</thead>
<tbody>
<tr>
<td style="border: solid #DFE2E5 1.0pt; border-top: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;">GUI.ACC</p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">5.1.9</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">H</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">This container will be show when an error or warning occurs.</span></p>
</td>
</tr>
</tbody>
</table>
<p><span style="display: none;">&nbsp;</span></p>
<table style="width: 525.0pt; background: white; border-collapse: collapse;" width="700">
<thead>
<tr>
<td style="border: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">TC ID</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Requirements</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Priority</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Scenario Description</span></strong></p>
</td>
</tr>
</thead>
<tbody>
<tr>
<td style="border: solid #DFE2E5 1.0pt; border-top: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;">FD.RD</p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">5.1.10</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">H</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">It will check compatibility for each screen.</span></p>
</td>
</tr>
</tbody>
</table>
<p><span style="display: none;">&nbsp;</span></p>
<table style="width: 525.0pt; background: white; border-collapse: collapse;" width="700">
<thead>
<tr>
<td style="border: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">TC ID</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Requirements</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Priority</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Scenario Description</span></strong></p>
</td>
</tr>
</thead>
<tbody>
<tr>
<td style="border: solid #DFE2E5 1.0pt; border-top: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;">BS.CGQ</p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">5.1.12</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">H</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">This plugin will check rate of answer correctness.</span></p>
</td>
</tr>
</tbody>
</table>
<p><span style="display: none;">&nbsp;</span></p>
<table style="width: 525.0pt; background: white; border-collapse: collapse;" width="700">
<thead>
<tr>
<td style="border: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">TC ID</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Requirements</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Priority</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Scenario Description</span></strong></p>
</td>
</tr>
</thead>
<tbody>
<tr>
<td style="border: solid #DFE2E5 1.0pt; border-top: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;">BS.WSC</p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">5.1.13</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">H</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">system that checks if a connection is established with cloud services.</span></p>
</td>
</tr>
</tbody>
</table>
<p><span style="display: none;">&nbsp;</span></p>
<table style="width: 525.0pt; background: white; border-collapse: collapse; margin-left: 6.75pt; margin-right: 6.75pt;" width="700">
<thead>
<tr>
<td style="border: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">TC ID</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Requirements</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Priority</span></strong></p>
</td>
<td style="border: solid #DFE2E5 1.0pt; border-left: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt; text-align: center;"><strong><span style="font-family: Helvetica; color: #24292e;">Scenario Description</span></strong></p>
</td>
</tr>
</thead>
<tbody>
<tr>
<td style="border: solid #DFE2E5 1.0pt; border-top: none; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;">GUI.SCP</p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">5.1.8</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">H</span></p>
</td>
<td style="border-top: none; border-left: none; border-bottom: solid #DFE2E5 1.0pt; border-right: solid #DFE2E5 1.0pt; padding: 4.5pt 9.75pt 4.5pt 9.75pt;">
<p style="margin-bottom: 12.0pt;"><span style="font-family: Helvetica; color: #24292e;">This plugin will work when users start to enter text to QIA. It will check typing errors.</span></p>

</td>

</tr>

</tbody>
</table>
<h1>6. CORRECTNESS AND PERFORMANCE Test</h1>
<p>it will be checked how many times the system will serve the same number of users and how long the user will have access to the information specified on the dashboard classified with the Watson tools. </p>
<p><span style="font-size: 14.0pt; font-family: 'Arial',sans-serif;">&nbsp;</span></p>