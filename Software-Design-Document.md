<h1>SEARCH BY QUESTION</h1>
Software Design Document
<hr></hr>
<h3>Table of Contents</h3>
<p><b>1 - Introduction</p></b>	
<p>1.1 - Purpose</p>	
<p>1.2 - Overview of the Project </p>	
<p><b>2 - Overall Description</p></b>		
<p>2.1 - Search by Question with IR-based Factoid Questions</p>	
<p><i>2.1.1 - Question Processing</i></p>
<p><i><p><i>2.1.1.1. Question Classification</i></p>
<p><i>2.1.1.2. Query Formulation</i></p>	
<p><i>2.1.2 - Passage Retrieval</i></p>	
<p><i>2.1.3 - Answer Processing</i></p>	
<p>2.2 - Using Multiple Information Sources: IBM’s Watson</p>
<p><i>2.1.1. How Does Watson Work?</i></p>
<p><i>2.1.2. How Watson Learns?</i></p>	
<p><b>3 - SEARCH BY QUESTION INTERFACE</p></b>	
<p><b>4 - ENVIRONMENT</p></b>
<p>4.1 IBM WATSON AND KNOWLEDGE STUDIO FOR SEARCH BY QUESTION</p>	
<p><b>5 – Development Tools</p></b>	
<p><b>6 – References</p></b>	
<hr></hr>		
<h3>List of Figures</h3>
<p>Figure-1: Process of N-gram Tilling</p>
<p>Figure-2: Search By Question Interface to search answers</p>
<p>Figure-3:  Releated to Question’s Answer page</p>
<p>Figure-4:  Show Releated The Other Source</p>

<hr></hr>
   <h2>1.Introduction</h2>

<p><h3>1.1	Purpose</p></h3>
         <p>The purpose of this document is describing Search by Question: Find results of asked question on the internet and list them. It aims to access an information faster even almost all category; history, science, sport, education etc. Moreover, the SRS document explains algorithms of how the system find answers of questions.</p>

<p>Today’s wealth of big data and the need for more complex evidence based decisions such as fails to keep up with available information cognitive computing enables people to create a profoundly new kind of value finding answers and insights locked away in volumes of data whether we consider a doctor diagnosing a patient a wealth manager advising a client on their retirement portfolio or even a chef creating a new recipe they need new approaches to put into context the volume of information they deal with on daily basis in order to derive value from it this process serves to enhance human expertise.</p>
         <p>Search by question system produces answers of asked question in English. Investigating about system started in 1960s . Early search by question system, is called question answering system that is basis of search by question, were developed for limited capabilities. In this project, system focus on kinds of questions which is asked by users, characteristics of refered data sources, and structures of produced correct answers. For identifying the future scope of search by question, this document includes also analyzes of system since its origin and classifies them based on varies criteria. </p>


<p><h3>1.2. Overview of the Project</p></h3>
        <p> Search by Question is basis of computers that will try to answer textual questions. The main point here is natural language processing, NLP for short, is a method for computers to analyze, understand, and make meaning from human language in a smart way. Through utilizing NLP, developers can promote and structure knowledge to perform works such translation, automatic summarization, named entity recognition, sentiment analysis, relationship extraction, speech recognition, topic segmentation etc. NLP at the present is based on deep learning. This models needs large amounts of taged data to learn and specify relevant relations, and combining this type of big data set is one of the main aims to NLP.</p>
         <p>To program NLPs, first worked on a more rule based solution which NLP just notices what words and phrases to search for in question to give particular answers when these phrases appeared again. This solution in process with machine learning algorithms. On the other hand, deep learning is more flexible. Because intuitive approach in that algorithms learn to specify intent of user from a lot of examples.</p>

<p>Basis of Search by Question is also question answering. For systems implementing, there were two significant process of question answering: IR-based question answering and knowledge based question answering. We use only IR-based question answering method for this project. </p>
         <p>Test about question answering was the computer that worked on answer the question that was “the Great Question Of Life The Universe and Everything” . Computer’s answer was 42, but the details of the this asked question were never unclosed. This took place in TV program that is called the Hitchhiker's Guide to the Galaxy. Another test was IBM’s Watson question-answering system, which is used for this project, won the game is called Jeopardy. The system answer the following question: What is your most inspired Novel the Author’s of "An account of the principalities of Wallachia and Moldovia”. The system answer both faster and logical to this question then human.</p> 
         <p>Search by Question more focuses on factoid questions. That is one of the significant difference between Question Answering and Search by Question. Factoid questions can be answered with basic facts expressed in any short text answer. For example, the following factoid questions can be answered with a short string expressing a date, personal name, or location:</p>
<p>(i)	When was Ataturk born?</p>
<p>(ii)	Who is the founder of Microsoft?</p>
<p>(iii)	Where is Başar Soft based?</p>

<p>The expected answers depend on kinds of asked questions. System deals with different kinds of questions and require different strategies to detect answers. Thus, following classifies questions on basis of kinds of asked question: factoid (what, where, when, why, who, how), confirmation (is, was, will etc.), hypothetical (what would happen), and also causal (how or why)</p>
         <p>Analysis of one of the significant processes that is used for Search by Question is in the below, with focusing on its application to factoid questions.</p>

       <h2>2. Overall Description</h2>

<h3>2.1. Search by Question with IR-based Factoid Questions</h3>
         <p>The aim of IR-based search by question is finding short text parts on the Internet or some other collection of documents for answer a question. There are three states of Search by Question with IR-based Factoid Questions: question processing, passage retrieval, answer processing.</p>

<b>2.1.1. Question Processing </b>    
        <p> The purpose of the question processing state is extracting a number of components of information from the question. The answer type defines the type of entity the answer consists of (person, date, location, etc.). The query defines the keywords that is used for IR system for using in searching for documents. Some systems extract a focus, that is the string of words in the question that are replaced in any answer string found by the answer. Some systems also categorize the question kind that could be a definition question, a y/n  question, a math question. For example, for the following question: </p>
            <p>Which universities have computer engineering departments in Turkey?  </p>
<p>The process of query produce results as the following:</p>
<p><b>Answer Type:</b> university</p>
<p><b>Query:</b> universities, computer engineering department, in Turkey</p>
<p><b>Focus:</b> computer engineering department</p>
<p>There are two most commonly tasks for question processing. Question classification and query formulation.</p>
<p><b><i>2.1.1.1. Question Classification</p></b></i>
         <p>Question classification task is used to specify kind of answer and similar class classifying of answer or named entity. Question as “Who leads Journey to Mars Project of NASA?” expects answer kind of person or question as “Where is the hagia sophia museum?” expects answer kind of location. In addition to, if user know the answer kind, every sentences or noun phrases in all documents for answer should not be analyzed by user, instead looking at, for example, just person. User could arrange set of probable answer kinds for question classifier from named entities as location, date, person.</p>

<p><b><i>2.1.1.2. Query Formulation</p></b></i>
         <p>Query formulation task is to create a list of keywords, which form a query that can be sent to information retrieval system, from asked question. What query to create also depends on application. If system is applied to Internet, keyword that is from every word in asked question can be created, and allow data search engine to remove any stopwords. Generally, the question word (where, when, etc.) is leaved out. In addition to, keywords could be created from just the expressions situated in the noun phrases in asked question, applying stopword lists to ignore verbs that mostly existing in searching text, also verbs with low content and functionally words.</p>

<b>2.1.2. Passage Retrieval</b>
        <p> The query which was created in the question processing state is next used to query an information retrieval system. It is either a general IR engine on a exclusive set of indexed documents or a data search engine. The result of this document retrieval phase is a set of documents.</p>
         <p>Even though set of documents is usually ranked by relevance, the answer to the question is probably not top ranked document. Because documents are not an convenient unit to rank with respect to the purpose of a search by question system. A highly relevant and large document that does not distinctly answer a question is not an optimal candidate for further processing.</p>
         <p>Hence, the next state is extracting a set of possible answer passages from the retrieved set of documents. The description of a passage is necessarily system dependent, but the characteristic units contain paragraphs, sentences, and sections. </p>
         <p>After these processes, passage retrieval could be performed. First, passages that in passage retrieval the returned documents which don’t include possible answers filtered out and then rank the rest by similarity of them to include an answer to the question. The first stage in this process is runing a named entity or answer kind classification on the retrieved passages. The answer kind which is determined from the question specify that the potential answer kinds that are expected to see in the answer. Therefore, documents which don’t include any entities of the right kind can be filtered out.</p>
         <p>The remaining passages are ranked, generally by supervised machine learning, trusting a small set of properties that could be smoothly extracted from a probable large number of answer passages, like: The rank of the document from that passage was extracted, the count of question keywords in the passage, the longest exact set of question keywords that takes place in the passage, the count of named entities of right kind in the passage.</p>

<b>2.1.3. Answer Processing</b>
         <p>The final state of search by question with IR-based factoid questions is extracting a particular answer from the passage. So, the user with an answer like 4,2 light years to the question “How many light years there are between Earth and Proxima b?” could be presented.</p>
         <p>Two classes of algorithms have been implemented to the answer processing task, one of them based on answer type pattern extraction and another one based on N-gram tiling.</p>
         <p>In the answer type pattern extraction methods for answer processing, information about the expected answer type together with regular expression forms is used. For example, for questions that’s answer type is a music , the answer type or entity that is named tagger on the candidate passage or sentence and return which entity is tagged with type music are run. Thus, examples that are in the below, the entities which are bold named are extracted from the candidate answer passages for the answer to the music and location questions:</p>
          <p> “What is the name of Tarkan's last album?”</p>
          <p> In September Tarkan’s last album <b>10</b> will be on the market.</p>
           <p> “What is the capital of Turkey?”</p>
             <p>This international conference will be take place in <b>Ankara</b>, capital of Turkey.</p>
         <p>On the other hand, the answers to some questions, like definition questions, are not similar to be a spesific named entity type. For these type of questions, instead of using answer types, hand written regular expression forms are used to support for extracting the answer. Moreover, these forms are useful in situations in that a passage includes multiple examples of the equal named entity type. Following examples show some forms for the question phrase (QP) and answer phrase (AP) of definition questions:</p>
<p><b>Form:</b> |AP| such as |QP|</p>
<p><b>Question:</b> What is react native?</p>
<p><b>Answer:</b>  Developers use this type of <u>tool that used for building native mobile apps with JavaScript</u> such as react native</p> 
<p>or</p>
<p><b>Form:</b> |QP| ,a |AP|</p> 
<p><b>Question:</b> What is blimp?</p>
<p><b>Answer:</b> Because of defecting of blimp<u>, a  housing attached to a camera which reduces the sound caused by the shutter click</u>, plans are postponed.</p>
        <p>The forms are particular to each question kind and are either written by manually or learned automatically by using relation extraction methods. Forms could be used with other information as properties in a classifier which ranks candidate answers.</p> 
 <p><a href="https://ibb.co/iNgN2w"><img src="https://preview.ibb.co/nDAFNw/ntln.png" alt="ntln" border="0"></a></p>
<p><i>Figure-1: Process of N-gram Tilling</i></p>
         <p>There is a another way to answer extraction, use data search that is based on N-gram tiling, or its other name is redundancy based approach[1]. First step of this method is that snippets returned from the data search engine, generated by a formulated query. Then, N-gram mining, every unigram, bigram, and trigram taking place in the snippet is extracted and weighted. The weight is a function of the count of snippets in that the N-gram taking place, and the weight of the query formulation forms that returned it. In the N-gram filtering state, N-grams are ranked by relevancing they match the expected answer type. Scores which are result of ranked are sum of weights of the query that retrieved coincident pages that build for each answer type. Then, canditates forms should be found. This occurs that for a given question kind, detect an question with question term and answer term, submit to search engine, download top X data documents, select relevant sentences for answer term, detect all substring and their numbers, select states with question term and answer term and replace them. The following example shows N-tilling process:</p>
<p><b>Question:</b> When was Alan Turing Born?</p>
<p><b>Answer:</b> Alan Turing (1912)</p>
<p><b>Question Term:</b> Alan Turing </p>
<p><b>Answer Term</b>: 1912</p>
<p>-	Alan Turing (1912-1954) was highly influential in the development of theoretical computer science</p>
<p>-	Alan Turing (1912-1954) devised a number of techniques for speeding the breaking of enemy ciphers during second world war.</p>
<p><b>Phrase:</b> Alan Turing (1912-1954), count= 2</p>
<p><b>Convert to:</b> |Name| (|Answer|)</p>

<h3>2.2. Using Multiple Information Sources: IBM’s Watson</h3>
        <p> Watson and its coginitive capabilities mirrors some of the key cognitive elements of human expertise systems that reason about problems like a human does when we as humans seek to understand something and make a decision we go through four key steps. First we observe visible phonemena and bodies of evidence, second we draw on what we know to interpret what we are seeing to generate hypotheses about what it means, third we evaluate which hypotheses are right or wrong, finally we decide choosing the option that seems best and acting accordingly. Just as humans become experts by going through the process of observation, evaluation  and decision making. Cognitive systems like Watson use similar processes to reason about the information in they read. Watson can also do this at massive speed and scale. </p>

<p><b>2.1.1. How Does Watson Work?</b></p>
         <p>Unlike conventional approaches to computing which can only handle neatly organized structured data such as what is stored in a database. Watson can understand unstructured data which is 80% of data today all of the information that is produced primarily by humans for other humans to consume[1]. This includes everything from literature, articles, and research reports to blogs posts and tweets. While structured data is governed by well defined fields that contain specified information Watson relies on natural language which is governed rules of grammar context and culture. It is implicit, ambiguous, complex and a challenge to process. While all human language difficult to parse. Certain idioms can be particularly challenging.  When it comes ro text Watson does not just look for key word matches or synonyms like a search engine. It actually reads it interprets text like a person. It does this by breaking down a sentence grammatically, relationally, and structurally. Discerning meaning from the semantics of the written material. Watson understands context. This is very different simple speech recognition which is how a computer translates human speech into a set of words. Watson tries to understand the real intent of the users language and uses that understanding to possibly extract logical responses and draw inferencest to potential answers through a broad array of linguistic models and algorithms.</p>

<p><b>2.1.2. How Watson Learns?</b></p>
         <p>When Watson goes to work in a particular field it learns the language, the jargon, and the mode of thought of that domain. Take the term cancer for instance, there are many different types of cancer and each type has different symptoms and treatment. However, those symptoms can also be associated with diseases other than cancer. Treatments can have side effects and affect people differently depending on many factors. Watson evaluate standard of care practices thousands of pages of literature that capture the the best science in the field and from all of that Watson identifies the therapies that offer the best choices for the doctor to consider in their treatment of the patient. With the guidance of human experts Watson collects the knowledge required to have literacy in a particular domain what is called a corpus of knowledge. Collecting a corpus starts with loading the relevant body of literature into Watson. Building the corpus also requires some human intervention to call through the information and discard anything that is out of date poorly regarded or immaterial to the problem domain. Next, the data is pre processed by Watson. Building indices and other metadata that make working with that content more efficient is known as ingestion, at this time Watson may also create a knowledge graph to assist in answering more precise questions.</p> 

<h2>3.SEARCH BY QUESTION INTERFACE</h2>
<p>The main screen part you see below is divided into 3 parts: header, content and footer. Header and footer fields are fixed and do not show variability. Content is dynamically changing. The system is designed to be responsive. It works in compatible view mode on all devices.
-	The header section is defaulted to default, but is designed for an option that can be changed as needed.
-	- Content includes 1 input, 1 logo, 1 search button, 1 virtual keyboard button, 1 modal and spellchecker plugin. 
1.	Logo: This is the section reserved for the search by question logos. It is fixed on every page.
2.	İnput: is a text field created for users to write their questions. A sample question is written on the inside 
        using a placeholder. The character limit for input is 160 characters.
3.	Search button: It is designed to submit the problem entered in the input field to the system. Optionally, the 
        enter key can be used.virtual board: It is specially designed for non-keyboard users. By default, it is off by 
        default.
4.	Spellchecker: It will be used to display the prompted typos to the user.
5.	Modal: Possible mistakes are the part designed to show the user.
         In the footer section, the link element designed to reach the information                       about the application and the name of the search by question. When we click on the link, we are directed to the information about the application.
</p>

 <p><a href="https://ibb.co/g5BrNG"><img src="https://preview.ibb.co/j3e0Gb/Whats_App_Image_2018_01_01_at_13_51_18.jpg" alt="Whats_App_Image_2018_01_01_at_13_51_18" border="0"></a></p>

<p><i> Figure-2: Search By Question Interface to search answers</i></p>

<p>Result screen: This page is accessed when the operation is successful as a result of the checks made in the home. In the content area of this screen there are 1 reply field, a copy button to copy the reply, a share area, a button to display the document where the reply is located, and a button to display all documents related to the reply.


1.	Answer field: Field created to show the result. If the result can not be found, a notification is written in this field that we can not find the result. If found, the result is written by itself. 
2.	Copy button: Used to copy found end result. It is used as an option. Sharing area: The answer is designed for you who share in social media. Usage is optional. Display related document button: This button is used to display the document where the result is. The button directs you to a new page.
3.	View all documents button: This button is used to display all documents related to the result. The button directs you to a new page.
</p>
<p><a href="https://ibb.co/bLSWNG"><img src="https://preview.ibb.co/gqWEbb/Whats_App_Image_2018_01_01_at_13_56_10.jpg" alt="Whats_App_Image_2018_01_01_at_13_56_10" border="0"></a></p>

<p><i> Figure-3:  Releated to Question’s Answer page.</i></p>

<p>1.	Source of documents page: In this page, the answers to the questions that the user has answered are shown. The number of documents is at least 1 document. For more than 10 relationship documents, pagenation is used. The number of documents about the question and the question asked are shown. Documents are shown separately. Keyword related to the question being asked and results are shown in different colors.</p>

 <p><a href="https://ibb.co/ihhWNG"><img src="https://preview.ibb.co/fOpBNG/Whats_App_Image_2018_01_01_at_14_09_11.jpg" alt="Whats_App_Image_2018_01_01_at_14_09_11" border="0"></a></p>

<p><i>Figure-4:  Show Releated The Other Source</i></p>
<p>Above Figures explain Search By Question’s System interfaces and  some tools for using system.</p>

## 4.ENVIRONMENT

<p>This state is about of Search By Question System’s environment.IBM Watson and Knowlage Studio are important development area for the system.</p>

<h3>4.1 IBM WATSON AND KNOWLEDGE STUDIO FOR SEARCH BY QUESTION</h3>

<p>It is a very complex  system.Subject matter experts can work together at a  a distance to annote with machine learning  or rules based methods,without having to create on eline  of code. Then apply your new model to solutions built with Watson Discovery Services.	</p>
	<p>Watson Knowledge Studio lets Watson discover meaning full insights in unsuctrucred text without any code.
	For example, you need to teach the system what is the virüs,crash or somethinh else,for our domain and what is therelationship between these entititws.Traditional technology rolayed only on programming or creating rules to costumize natural language.Now with IBM Watson knowledge studio,you can teach Watson about your specific interest area,faster.</p>
	<p>Experts in any field can train Watson to acclerate train  you can free any documents used in Watson natural language understanding.Then you can find  the  results to meet your requirements.Knowledge studio creates machine learning model based on your  training Watson can learn  its own  and identify and relationships go beyeond  in these your training.</p>
<p>We use this model to build content analysis application use in Watson discovery or Watson Explorer.Knowledge studio is used to train Watson identify crirical to stop cyber security attacks.</p>

## 5. Development Tools

<p>•	Bluemix - IBM Cloud System for use Watson.[3]</p>
<p>•	Natural Language Understanding.</p>
<p>•	Watson Knowledge Studio - This tool will use train to Natural Language Understanding tool.</p>
<p>•	Watson Explorer - This tool will use analytics for unstructured data.</p>
<p>•	Used Programming Languages: PHP, Nodejs</p>

## 6. References

<p>[1] Marr, B. “The Rise Of Thinking Machines: How IBM’s Watson Takes On The World”. Forbes</p>
<p>goo.gl/173y78</p>
<p>Last access date: 27.12.2017</p>
<p>[2] Ta-Cheng Chen, C. “IAs Based Approach for Reliability Redundancy Allocation Problems”. Science Direct</p>
<p>http://www.sciencedirect.com/science/article/pii/S0096300306005042</p>
<p>Last access date: 08.12.2017</p>
<p>[3] IBM, “IBM Cloud”. </p>
<p>https://console.bluemix.net/catalog/</p>
<p>Last access date: 07.12.2017</p>
