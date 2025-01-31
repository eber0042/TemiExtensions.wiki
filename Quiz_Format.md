<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Quiz System Formatting Guide</h1>
<h2>Lookup Table</h2>
<h3>Table 2: Guide for Creating Questions</h3>
<h4>Quiz Structure</h4>
<ul>
<li><code inline="">&lt;Quiz#&gt;</code>: Defines the start of a quiz question.</li>
<li><code inline="">&lt;end&gt;</code>: Marks the end of a quiz question.</li>
<li>The name 'Quiz#' is an identifier in the save data. Ensure the numbering follows a sequential format (e.g., <code inline="">Quiz1</code>, <code inline="">Quiz2</code>, etc.).</li>
</ul>
<h4>Question Attributes</h4>

Attribute | Type | Description
-- | -- | --
text:-> | String | The question text. Start with the type of question (e.g., Single Answer, Multiple Answers). Do not use "" as it is interpreted as part of the question.
image:-> | R.drawable | Specifies an image if imageQuestion is true. If no image is used, set to R.drawable.image4 by default. Change # in R.drawable.# to an available image name.
background:-> | R.drawable | Specifies a background image. If no background is used, set to R.drawable.image3 by default. Change # in R.drawable.# to an available background image name.
textQuestion:-> | Boolean | Determines whether the question contains text. Set true to display text, false otherwise.
imageQuestion:-> | Boolean | Determines whether the question contains an image. Set true to display an image, false otherwise.
singleOn:-> | Boolean | If true, limits the answer selection to one choice. This takes the highest priority.
OnCorrect:-> | Boolean | If true, allows multiple correct answers. If singleOn is true, it takes priority.
surveyOn:-> | Boolean | If true, the question will not have a score. If singleOn or OnCorrect is true, they take priority.
columnLength:-> | Int | Controls the number of rows in the question layout. Adjust to format the question for better UI compatibility.
scoreType:-> | String | Defines scoring type. all counts all answers toward the score, while s only counts correct answers.
texts:-> | List | Defines answer options. Each answer must be formatted as * [ANSWER] ; [TRUE/FALSE].


<hr>
<h2>Sample Quiz Questions</h2>
<h3>Single Choice Question with Image</h3>
<pre><code>&lt;Quiz1&gt;
text:-&gt; Single Answer: Which planet is known as the Red Planet?
image:-&gt; R.drawable.image4
background:-&gt; R.drawable.image3
textQuestion:-&gt; true
imageQuestion:-&gt; true
singleOn:-&gt; true
OnCorrect:-&gt; false
surveyOn:-&gt; false
columnLength:-&gt; 3
scoreType:-&gt; s
texts:-&gt;
* Mars ; true
* Venus ; false
* Jupiter ; false
* Saturn ; false
* Earth ; false
* Neptune ; false
&lt;end&gt;
</code></pre>
<h3>Multiple Choice Question with Selection Equal to Number of Correct Answers</h3>
<pre><code>&lt;Quiz5&gt;
text:-&gt; Multiple Answers: Which of the following animals are mammals?
image:-&gt; R.drawable.image4
background:-&gt; R.drawable.image3
textQuestion:-&gt; true
imageQuestion:-&gt; false
singleOn:-&gt; false
OnCorrect:-&gt; true
surveyOn:-&gt; false
columnLength:-&gt; 3
scoreType:-&gt; s
texts:-&gt;
* Dolphin ; true
* Shark ; false
* Bat ; true
* Crocodile ; false
* Elephant ; true
* Turtle ; false
&lt;end&gt;
</code></pre>
<h3>Survey Question</h3>
<pre><code>&lt;Quiz10&gt;
text:-&gt; Survey: Did you enjoy taking the quiz?
image:-&gt; R.drawable.image4
background:-&gt; R.drawable.like
textQuestion:-&gt; true
imageQuestion:-&gt; false
singleOn:-&gt; false
OnCorrect:-&gt; false
surveyOn:-&gt; true
columnLength:-&gt; 1
scoreType:-&gt; all
texts:-&gt;
* Yes ; true
* No ; true
&lt;end&gt;
</code></pre>
<hr>
<h2>Important Notes</h2>
<ul>
<li><strong>Minimum Requirement:</strong> At least two questions per quiz—one random and one fixed (e.g., survey question at the end). If only one question exists, the application will crash.</li>
<li><strong>Randomization:</strong> The quiz randomizes the question order except for the last question. Randomization can be disabled in the code, but a minimum of two questions is still required.</li>
<li><strong>Formatting Tips:</strong> Ensure all answers are properly formatted under <code inline="">texts:-&gt;</code> with <code inline="">*</code> as a prefix. Boolean attributes should be explicitly set to <code inline="">true</code> or <code inline="">false</code>.</li>
</ul>
<p>This guide provides a structured way to create quizzes while maintaining application compatibility.</p></body></html><!--EndFragment-->
</body>
</html>