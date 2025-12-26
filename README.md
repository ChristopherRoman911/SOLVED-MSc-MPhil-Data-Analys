Download Link: https://assignmentchef.com/product/SOLVED-MSc-MPhil-Data-Analys

<p></p>
<p>
	<b><span>MSc</span></b><b><span>/</span></b><b><span>MPhil</span></b><b><span> </span></b><b><span>Data</span></b><b><span> </span></b><b><span>Analysis</span></b><b><span> </span></b><b><span>Assessment</span></b> 
</p>
<p>
	<b><i><span>Attitudes to</span></i></b><b><i><span> </span></i></b><b><i><span>Immigration in Contemporary</span></i></b><b><i><span> </span></i></b><b><i><span>Britain</span></i></b>
</p>
<p>
	<b>Due:</b><b> </b>12 noon, Monday, Week&nbsp;10 MT
</p>
<p>
	<b>Medium: </b>PDF only
</p>
<p>
	<b>Submission</b>: Inspera
</p>
<p>
	A Professor has hired you to assist with the&nbsp;analysis&nbsp;of a UK&nbsp;social&nbsp;survey&nbsp;dataset&nbsp;on&nbsp;public&nbsp;attitudes toward immigration.&nbsp;The purpose of&nbsp;the project is twofold:
</p>
<p>
	1. <b>Identify which factors </b><b>are</b><b> </b><b>associated with people’s views</b><b> </b><b>about immigration</b>,&nbsp;and
</p>
<p>
	2. <b>Quantify the strength</b><b> </b><b>and</b><b> </b><b>di</b><b>rection</b><b> </b><b>of</b><b> </b><b>these</b><b> </b><b>relationships</b>.
</p>
<p>
	The Professor does not have time to&nbsp;carry&nbsp;out&nbsp;the&nbsp;analysis&nbsp;themselves&nbsp;and is&nbsp;relying&nbsp;on&nbsp;you&nbsp;to&nbsp;examine the data carefully, justify your&nbsp;analytical&nbsp;decisions,&nbsp;and&nbsp;summarise your&nbsp;findings&nbsp;clearly.&nbsp;You are&nbsp;expected&nbsp;to:
</p>
<p>
	• <b>Interrogate the dataset thoroughly</b>,&nbsp;using&nbsp;appropriate&nbsp;descriptive&nbsp;and inferential&nbsp;methods.
</p>
<p>
	• <b>Explain the analytical choices you make</b><b> </b>(e.g.,&nbsp;how&nbsp;you&nbsp;structure&nbsp;models, which&nbsp;variables you include).
</p>
<p>
	• <b>Present well-designed tables and figures </b>that&nbsp;support your&nbsp;conclusions.
</p>
<p>
	• <b>Avoid raw, unedited R output. </b>The Professor has&nbsp;a&nbsp;strong&nbsp;aversion&nbsp;to&nbsp;copy-and-paste&nbsp;console dumps; all results must be formatted&nbsp;clearly&nbsp;and&nbsp;thoughtfully.
</p>
<p>
	• <b>Produce a coherent narrative</b><b> </b>that&nbsp;explains what&nbsp;predicts&nbsp;attitudes&nbsp;toward immigration&nbsp;and how&nbsp;strongly.
</p>
<p>
	• <b>Draw conclusions grounded strictly in your a</b><b>nalysis</b><b> </b><b>of</b><b> </b><b>the</b><b> </b><b>dataset.</b><b> </b>A&nbsp;literature&nbsp;review is <b>not </b>required and will not&nbsp;be&nbsp;assessed.
</p>
<p>
	<span>•</span> 
</p>
<p>
	Your final report should be <b>no</b><b> </b><b>more</b><b> </b><b>than</b><b> </b><b>3000 words</b>,&nbsp;excluding&nbsp;tables&nbsp;and&nbsp;figures. Headings,&nbsp;subheadings and figure/table captions do not&nbsp;count&nbsp;toward&nbsp;the word limit.
</p>
<p>
	A bibliography is <b>not </b>required; you&nbsp;should not include one. You&nbsp;must include, in&nbsp;an&nbsp;appendix, <b>all R code used to generate your results</b>. The&nbsp;appendix is not&nbsp;included&nbsp;in&nbsp;the word&nbsp;count.
</p>
<p>
	This code&nbsp;should be <b>commented clearly</b>,&nbsp;so the purpose&nbsp;of each block is&nbsp;immediately&nbsp;obvious.
</p>
<p align="justify">
	If&nbsp;you are unsure about how to treat&nbsp;a variable,&nbsp;structure&nbsp;an&nbsp;analysis,&nbsp;present&nbsp;a&nbsp;result,&nbsp;or&nbsp;choose&nbsp;a&nbsp;model, you must make&nbsp;your own decision. The ability to&nbsp;do&nbsp;this&nbsp;independently is&nbsp;part&nbsp;of&nbsp;what&nbsp;is&nbsp;being assessed.
</p>
<p>
	<b>Assignment</b><b> </b><b>Dataset</b><b> </b><b>Allocation</b> 
</p>
<p>
	For the purposes of&nbsp;this assessment,&nbsp;students are divided&nbsp;into&nbsp;two&nbsp;groups.
</p>
<p>
	Your allocated dataset depends on&nbsp;your <b>birth</b><b> </b><b>month</b>:
</p>
<p>
	• &nbsp;&nbsp;&nbsp;&nbsp;If&nbsp;you were <b>born in</b><b> </b><b>January–June</b>, you must work with <i>dataset_</i><i> </i><i>1.RDS</i> 
</p>
<p>
	• &nbsp;&nbsp;&nbsp;&nbsp;If&nbsp;you were <b>born in</b><b> </b><b>July–De</b><b>cember</b>, you must work with <i>dataset_2.RDS</i><i> </i>•
</p>
<p>
	This allocation is&nbsp;fixed and you must use the&nbsp;dataset&nbsp;assigned&nbsp;to you.
</p>
<p>
	The&nbsp;file you have been assigned already contains&nbsp;only your&nbsp;allocated&nbsp;cases;&nbsp;the&nbsp;subset&nbsp;variable&nbsp;is&nbsp;for internal use only and you&nbsp;can ignore&nbsp;it.
</p>
<p>
	<b>Codebook</b><b> </b>(same for both datasets)
</p>

	<p>
		<b>serial</b> 
	</p>
	<p>
		5-digit numeric ID for&nbsp;each respondent.
	</p>
	<p>
		<b>subset</b> 
	</p>
	<p>
		<b>1</b><b> </b>= Dataset&nbsp;1
	</p>
	<p>
		<b>2</b><b> </b>= Dataset 2
	</p>
	<p>
		<b>age</b> 
	</p>
	<p>
		Age in whole years&nbsp;(18-99).
	</p>
	<p>
		<b>female</b> 
	</p>
	<p>
		<b>1</b><b> </b>=&nbsp;Female
	</p>
	<p>
		<b>0</b><b> </b>= Male
	</p>
	<p>
		<b>urban</b> 
	</p>
	<p>
		<b>1</b><b> </b>= Urban&nbsp;area
	</p>
	<p>
		<b>0</b><b> </b>= Rural&nbsp;area
	</p>
	<p>
		<b>london</b> 
	</p>
	<p>
		<b>1</b><b> </b>= Lives in London
	</p>
	<p>
		<b>0</b><b> </b>= Does not live in London
	</p>
	<p>
		<b>bornUK</b> 
	</p>
	<p>
		<b>1</b><b> </b>= Born in the&nbsp;UK
	</p>
	<p>
		<b>0</b><b> </b>= Born outside&nbsp;the&nbsp;UK
	</p>
	<p>
		<b>graduate</b> 
	</p>
	<p>
		<b>1</b><b> </b>= Degree-level qualification
	</p>
	<p>
		<b>0</b><b> </b>= No&nbsp;degree
	</p>
	<p>
		<b>renter</b> 
	</p>
	<p>
		<b>1</b><b> </b>= Rents&nbsp;their home
	</p>
	<p>
		<b>0</b><b> </b>= Owns their home&nbsp;(including mortgage)
	</p>
	<p>
		<b>contact</b> 
	</p>
	<p>
		<b>1</b><b> </b>= Has meaningful contact with immigrants
	</p>
	<p>
		<b>0</b><b> </b>= No meaningful&nbsp;contact
	</p>
	<p>
		<b>occ</b><b>_</b><b>class</b> 
	</p>
	<p>
		Occupation group:
	</p>
	<p>
		<b>1</b><b> </b><b>= </b>manager_prof
	</p>
	<p>
		<b>2</b><b> </b><b>= </b>intermediate
	</p>
	<p>
		<b>3</b><b> </b><b>= </b>working_class
	</p>
	<p>
		<b>hh_inc</b> 
	</p>
	<p>
		Gross household income&nbsp;(£ per year). Top-coded at £200,000.
	</p>

<p>
	<b>imm_att5</b> 
</p>
<p>
	Attitude toward immigration&nbsp;(1-5&nbsp;scale):
</p>
<p>
	<b>1</b><b> </b>= Very bad&nbsp;for Britain
</p>
<p>
	<b>2</b><b> </b>=&nbsp;Quite bad
</p>
<p>
	<b>3</b><b> </b>= Neither good nor bad
</p>
<p>
	<b>4</b><b> </b>=&nbsp;Quite good
</p>
<p>
	<b>5</b><b> </b>= Very good for&nbsp;Britain
</p>
<p>
	(Higher values&nbsp;= more favourable)
</p>
<p>
	<b>zodiac</b> 
</p>
<p>
	Birth&nbsp;sign&nbsp;(categorical):
</p>
<p>
	1&nbsp;= Aries,
</p>
<p>
	2&nbsp;= Taurus
</p>
<p>
	3&nbsp;=&nbsp;Gemini
</p>
<p>
	4&nbsp;=&nbsp;Cancer
</p>
<p>
	5&nbsp;=&nbsp;&nbsp;Leo
</p>
<p>
	6&nbsp;= &nbsp;Virgo
</p>
<p>
	7&nbsp;= Libra
</p>
<p>
	8&nbsp;=&nbsp;Scorpio
</p>
<p>
	9&nbsp;=&nbsp;Sagittarius
</p>
<p>
	10&nbsp;=&nbsp;Capricorn
</p>
<p>
	11&nbsp;= Aquarius
</p>
<p>
	12&nbsp;=&nbsp;Pisces
</p>
<p>
	<b>AI</b><b> / </b><b>LLM</b><b> </b><b>USE</b><b> </b><b>POLICY</b><b> </b><b>FOR</b><b> </b><b>THIS</b><b> </b><b>ASSIGNMENT</b>
</p>
<p>
	<b>You are permitted to use LLMs</b><b> </b><b>(ChatGPT, Claude, Copilot,</b><b> </b><b>etc.)</b><b> </b><b>under</b><b> </b><b>the</b><b> </b><b>following</b><b> </b><b>conditions:</b> 
</p>
<p>
	<b>1. You may use an LLM</b><b> </b><b>to help you with:</b> 
</p>
<p>
	• <b>debugging your R code</b><b> </b>(e.g.,&nbsp;“Why am&nbsp;I getting&nbsp;this&nbsp;error?”)
</p>
<p>
	• <b>reminding you of</b><b> </b><b>R syntax</b><b> </b>(e.g., “How&nbsp;do&nbsp;I make&nbsp;a&nbsp;scatterplot?”)
</p>
<p>
	• <b>general concep</b><b>tual understanding</b><b> </b>(e.g., “What&nbsp;does&nbsp;R-squared mean?”)
</p>
<p>
	• <b>explaining an output that</b><b> </b><b>you</b><b> </b><b>have</b><b> </b><b>already</b><b> </b><b>generated</b><b> </b>(e.g.,&nbsp;“Here&nbsp;is&nbsp;my&nbsp;regression&nbsp;table — what is a slope&nbsp;coefficient?”)
</p>
<p>
	These uses are acceptable <b>as long as</b><b> </b><b>the</b><b> </b><b>analysis</b><b> </b><b>is your</b><b> </b><b>own</b>,&nbsp;based&nbsp;on&nbsp;the&nbsp;dataset&nbsp;provided.
</p>
<p>
	<b>2. You may NOT use an LLM</b><b> </b><b>for:</b> 
</p>
<p>
	• <b>running or inter</b><b>preting analyses directly</b><b> </b><b>from</b><b> </b><b>the</b><b> </b><b>assignment</b><b> </b><b>instructions</b><b> </b><b>without looking at your own</b><b> </b><b>data</b> 
</p>
<p>
	• <b>writing your report</b><b> </b><b>for you</b> 
</p>
<p>
	• <b>generating numerical results</b><b> </b>(means, SDs, p-values,&nbsp;correlations,&nbsp;regression&nbsp;coefficients, etc.)
</p>
<p>
	• <b>inventing int</b><b>erpretations that do not match your</b><b> </b><b>actual</b><b> </b><b>output</b> 
</p>
<p>
	• <b>selecting variables or describing patterns without referring to</b><b> </b><b>the</b><b> </b><b>actual</b><b> </b><b>dataset</b><b> </b>If&nbsp;your report contains interpretations or claims that do&nbsp;NOT&nbsp;match your&nbsp;submitted&nbsp;R&nbsp;output,&nbsp;this will be treated as&nbsp;academic misconduct.
</p>
<p>
	<b>3. All numerical results must come from</b><b> </b><b><i>your own </i></b><b>R analysis</b><b> </b><b>of</b><b> </b><b>the provided</b><b> </b><b>dataset.</b> 
</p>
<p>
	<b>4. All figures and tables must be produced by</b><b> </b><b><i>your</i></b><b><i> </i></b><b><i>own</i></b><b><i> </i></b><b><i>script</i></b> 
</p>
<p>
	Screenshots or AI-generated plots are not acceptable.
</p>
<p>
	<b>5. You are responsible for the accuracy of</b><b> </b><b>everything you</b><b> </b><b>submit.</b> 
</p>
<p>
	If&nbsp;you use an LLM to help explain&nbsp;something,&nbsp;you&nbsp;must&nbsp;still&nbsp;check:
</p>
<p>
	• &nbsp;&nbsp;&nbsp;&nbsp;the&nbsp;meaning is&nbsp;correct,
</p>
<p>
	• &nbsp;&nbsp;&nbsp;&nbsp;the interpretation fits your&nbsp;actual&nbsp;numbers,
</p>
<p>
	• &nbsp;&nbsp;&nbsp;&nbsp;the description&nbsp;matches your&nbsp;actual&nbsp;plot,
</p>
<p>
	• &nbsp;&nbsp;&nbsp;&nbsp;nothing contradicts your&nbsp;analysis.
</p>
<p>
	<b>6. Your submitted R script. mus</b><b>t run</b><b> </b><b>and reproduce</b><b> </b><b>all</b><b> </b><b>numbers</b><b> </b><b>in your</b><b> </b><b>report.</b> 
</p>
<p>
	If&nbsp;your text and your&nbsp;script. do not match, that will&nbsp;be&nbsp;taken&nbsp;as&nbsp;evidence&nbsp;that you&nbsp;did&nbsp;not&nbsp;do&nbsp;the&nbsp;analysis yourself.
</p>
<p>
	<b>In</b><b> </b><b>short:</b> 
</p>
<p align="justify">
	AI tools may help you&nbsp;understand and debug your work. They may&nbsp;NOT&nbsp;replace your&nbsp;statistical&nbsp;analysis, your interpretation, or your judgment. Your report&nbsp;must&nbsp;reflect <i>yo</i><i>ur own</i><i> </i><i>engagement</i><i> </i>with&nbsp;the dataset and&nbsp;the&nbsp;course material.
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com