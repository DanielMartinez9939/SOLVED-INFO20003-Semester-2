Download Link: https://assignmentchef.com/product/SOLVED-INFO20003-Semester-2

<p></p>
<p>
	<b><span>INFO</span></b><b><span>20003</span></b><span> </span><b><span>Semester</span></b><span> </span><b><span>2,</span></b><span> </span><b><span>2025</span></b> 
</p>
<p>
	<b><span>Assignment</span></b><span> </span><b><span>2</span></b><span> </span><b><span>:</span></b><span> </span><b><span>SQL</span></b> 
</p>
<p>
	<b>Due</b><b>:</b> <b>Week</b> <b>8</b> <b>-</b> <b>Friday</b> <b>19</b><b>th</b> <b>September</b> <b>2025,</b> <b>6</b> <b>:00</b><b>PM</b> <b>Melbourne</b> <b>Time</b><b>.</b> 
</p>
<p>
	<strong>Case: The Best Movie Recommendations Ever! (BMRE!)</strong>
</p>
<p>
	<b><i>Inspired by the Netflix Challenge x Community Ratings x Streaming Pla</i></b><b><i>tforms</i></b> 
</p>
<p>
	<span><strong>Introduction</strong></span> 
</p>
<p>
	In the&nbsp;2000s,&nbsp;Netflix&nbsp;had a contest&nbsp;(‘The&nbsp;Netflix&nbsp;Prize’) to find the&nbsp;best&nbsp;ratings&nbsp;prediction algorithm to&nbsp;improve&nbsp;&nbsp;recommendations for&nbsp;its&nbsp;users. This was one of the early&nbsp;releases&nbsp;of&nbsp;a&nbsp;large&nbsp;real-world&nbsp;dataset for&nbsp;data&nbsp;scientists&nbsp;and&nbsp;machine&nbsp;learning/AI&nbsp;researchers. Since then, there are&nbsp;many other&nbsp;movie-related datasets&nbsp;that&nbsp;have&nbsp;been released, for&nbsp;both&nbsp;researchers, as well as for everyday&nbsp;movie&nbsp;enthusiasts&nbsp;(like&nbsp;us)!
</p>
<p>
	Inspired&nbsp;by the&nbsp;Netflix&nbsp;Prize, we&nbsp;present –&nbsp;“The&nbsp;Best&nbsp;Movie&nbsp;Recommendations&nbsp;Ever!”  – a&nbsp;new challenge.
</p>
<p>
	Assume you are&nbsp;part of a team of&nbsp;movie&nbsp;fans&nbsp;and&nbsp;AI&nbsp;experts&nbsp;looking&nbsp;to&nbsp;make&nbsp;the&nbsp;best&nbsp;recommendation&nbsp;algorithm.&nbsp;Because you are the database expert&nbsp;in the team, you&nbsp;are&nbsp;placed&nbsp;in&nbsp;charge&nbsp;of&nbsp;the&nbsp;database&nbsp;management&nbsp;and querying.
</p>
<p>
	<b>IMPORTANT</b><b>:</b> <b>You</b> <b>do</b> <b>not</b> <b>have</b> <b>to</b> <b>do</b> <b>any</b> <b>AI</b><b>/</b><b>ML</b> <b>stuff</b> <b>for</b> <b>this</b> <b>assignment</b><b>,</b> <b>just</b> <b>the</b> <b>SQL</b><b>.</b> <b>For</b> <b>the</b> <b>purposes</b> <b>of </b><b>anonymity</b><span> </span><b>of</b><span> </span><b>Internet</b><span> </span><b>users</b><b>,</b><span> </span><b>and</b><span> </span><b>respecting</b><span> </span><b>the</b><span> </span><b>intellectual</b><span> </span><b>property</b><span> </span><b>of</b><span> </span><b>real</b><b>-</b><b>world</b><span> </span><b>movie</b><span> </span><b>platforms</b><b>,</b><span> </span><b>note</b><span> </span><b>that</b><span> </span><b>the</b><span> </span><b>data</b><span> </span><b>given</b><span> </span><b>for</b><span> </span><b>this</b><span> </span><b>assignment</b><span> </span><b>are</b><span> </span><b>synthetic</b><b>.</b>
</p>
<p align="justify">
	<b><span>Description</span><br>
</b> 
</p>
<p align="justify">
	<b>The following description expl</b><b>ains what data is</b><b> </b><b>made available</b><b> </b><b>to</b><b> </b><b>you.</b><b> </b><b>Be</b><b> </b><b>careful</b><b> </b><b>as</b><b> </b><b>many</b><b> </b><b>tables</b><b> </b><b>share</b><b> </b><b>identical</b><b> attribute</b><b> </b><b>names, to simulate</b><b> </b><b>real-world datasets.</b><b> Assume that there are</b><b> </b><b>no discrepancies</b><b> </b><b>between the</b><b> </b><b>different</b><b> </b><b>tables (e.g.,</b><b> </b><b>Netflix year of release is the</b><b> </b><b>same</b><b> </b><b>as</b><b> </b><b>IMDB’s</b><b> </b><b>year</b><b> </b><b>of</b><b> </b><b>release –</b><b> </b><b>see</b><b> </b><b>below).</b> 
</p>
<p align="justify">
	Netflix&nbsp;records, for each&nbsp;movie, a&nbsp;unique&nbsp;Netflix&nbsp;Movie&nbsp;ID&nbsp;(e.g., 80234304),&nbsp;movie title, year&nbsp;of&nbsp;release.&nbsp;Each&nbsp;movie&nbsp;is given&nbsp;ratings, where a&nbsp;rating&nbsp;record consists of the&nbsp;numeric&nbsp;rating&nbsp;(0-5&nbsp;inclusive,&nbsp;integers), the&nbsp;timestamp&nbsp;of&nbsp;the&nbsp;rating, and a&nbsp;unique anonymous&nbsp;user&nbsp;ID.&nbsp;For&nbsp;privacy,&nbsp;no other&nbsp;user&nbsp;data&nbsp;is&nbsp;given.
</p>
<p>
	Now,&nbsp;in this&nbsp;new challenge, we also obtain&nbsp;data from the&nbsp;comprehensive&nbsp;Internet&nbsp;Movie&nbsp;Database&nbsp;(IMDB),&nbsp;with&nbsp;a&nbsp;record for each&nbsp;movie.&nbsp;Each&nbsp;IMDB&nbsp;movie&nbsp;record&nbsp;has an&nbsp;IMDB&nbsp;Movie&nbsp;ID&nbsp;(e.g., tt12584954), the&nbsp;movie title, year&nbsp;of&nbsp;release, averageIMDB&nbsp;rating&nbsp;(decimal from 0.0 to&nbsp;10.0&nbsp;inclusive),&nbsp;number of&nbsp;people who&nbsp;have&nbsp;rated,&nbsp;and classification&nbsp;(e.g.,&nbsp;PG-13, or&nbsp;R).&nbsp;Each&nbsp;movie&nbsp;record&nbsp;is associated with a&nbsp;lead&nbsp;director and&nbsp;up&nbsp;to&nbsp;five&nbsp;main actor(s)/actress(es). &nbsp;Finally, each&nbsp;movie&nbsp;record&nbsp;has at&nbsp;least&nbsp;one genre&nbsp;(e.g.,&nbsp;only&nbsp;Comedy,&nbsp;or&nbsp;Comedy&nbsp;+&nbsp;Drama,&nbsp;etc)., and one&nbsp;language&nbsp;(e.g., ‘EN’ for&nbsp;English,&nbsp;using the 2-letter&nbsp;ISO&nbsp;code for&nbsp;languages).
</p>
<p>
	IMDB also&nbsp;uses some data from&nbsp;MetaCritic, which&nbsp;is&nbsp;a&nbsp;collection&nbsp;of&nbsp;critics&nbsp;scores for&nbsp;each&nbsp;movie.&nbsp;MetaCritic&nbsp;data <span>records comprise of the&nbsp;IMDB&nbsp;Movie&nbsp;ID, Source, and&nbsp;Score&nbsp;(0-100&nbsp;inclusive,&nbsp;integer);&nbsp;a&nbsp;movie&nbsp;can&nbsp;have&nbsp;any&nbsp;number&nbsp;of scores&nbsp;(e.g., one from a&nbsp;newspaper, the other from&nbsp;a&nbsp;film&nbsp;blogger).</span> 
</p>
<p>
	Another&nbsp;reputable data source&nbsp;is&nbsp;RottenTomatoes, a&nbsp;movie&nbsp;review database.&nbsp;Each&nbsp;RottenTomatoes&nbsp;movie&nbsp;review&nbsp;record&nbsp;has a&nbsp;unique&nbsp;RottenTomatoes&nbsp;ID&nbsp;(e.g., ‘the_lord_of_the_rings_the_fellowship_of_the_ring’), a <span>‘Tomatometer’ critics score&nbsp;(0-100&nbsp;inclusive,&nbsp;integer), and a ‘Popcornmeter’ audience&nbsp;score&nbsp;(0-100&nbsp;inclusive,&nbsp;integer).</span> 
</p>
<p>
	Finally, we also draw&nbsp;upon ‘tag’ data&nbsp;(like&nbsp;hashtags&nbsp;on social&nbsp;media)&nbsp;from&nbsp;the&nbsp;MovieLens&nbsp;recommendation&nbsp;service&nbsp;(inspired&nbsp;by&nbsp;Harper &amp;&nbsp;Konstan,&nbsp;2015). Anonymised&nbsp;users contribute tags to&nbsp;movies,&nbsp;in the form. of&nbsp;records containing the&nbsp;MovieLens&nbsp;User&nbsp;ID,&nbsp;MovieLens&nbsp;Movie&nbsp;ID, the tag, and a timestamp.
</p>
<p>
	Luckily, your teammates&nbsp;in this challenge&nbsp;have also supplied&nbsp;mappings&nbsp;in the following&nbsp;tables:&nbsp;imdb_to_netflix, imdb_to_rottentomatoes, and&nbsp;imdb_to_movielens&nbsp;(all self-explanatory) to&nbsp;link&nbsp;movie&nbsp;records across all&nbsp;data sources/platforms.&nbsp;Note that a&nbsp;movie&nbsp;*may or&nbsp;may&nbsp;not*&nbsp;have corresponding&nbsp;IDs&nbsp;in all&nbsp;tables&nbsp;(e.g.,&nbsp;a&nbsp;new&nbsp;movie&nbsp;in&nbsp;cinemas&nbsp;may only&nbsp;have an&nbsp;IMDB&nbsp;record and&nbsp;no other&nbsp;corresponding&nbsp;records).
</p>
<p>
	<span><strong>The Data Model</strong></span> 
</p>
<p>
	The&nbsp;Data&nbsp;Model from&nbsp;MySQL Workbench&nbsp;is&nbsp;provided&nbsp;in&nbsp;Figure&nbsp;1.
</p>
<p>
	FIGURE&nbsp;1.&nbsp;DATA&nbsp;MODEL&nbsp;FOR&nbsp;BMRE!
</p>
<p>
	 
</p>
<p>
	<strong>Assignment 2 Setup</strong>
</p>
<p>
	<i>Please pay special attention to the pen</i><i>alties listed</i><i> </i>[].
</p>
<p>
	A dataset&nbsp;is&nbsp;provided which you can&nbsp;use when developing your&nbsp;solutions.&nbsp;To&nbsp;set&nbsp;up&nbsp;the&nbsp;dataset,&nbsp;download&nbsp;the&nbsp;file <b>BMRE.sql </b>from the Assignment&nbsp;link on Canvas and&nbsp;run&nbsp;it&nbsp;in Workbench.&nbsp;This&nbsp;script&nbsp;creates&nbsp;the&nbsp;database&nbsp;tables&nbsp;and&nbsp;populates them with data.
</p>
<p>
	The sample dataset&nbsp;provided&nbsp;is a&nbsp;basic, synthetic, extract&nbsp;and&nbsp;not&nbsp;necessarily&nbsp;the&nbsp;‘full&nbsp;data‘.&nbsp;You&nbsp;may&nbsp;find&nbsp;that&nbsp;you&nbsp;may&nbsp;need to add some&nbsp;more sample data&nbsp;in&nbsp;Workbench to fully&nbsp;test&nbsp;edge&nbsp;cases&nbsp;for&nbsp;queries.
</p>
<p>
	<b>Note that this dataset is</b><b> </b><b>provided for you to experiment with,</b><b> </b><b>but</b><b> </b><b>it</b><b> </b><b>is</b><b> </b><b>NOT the</b><b> </b><b>same</b><b> </b><b>dataset</b><b> </b><b>as</b><b> </b><b>what</b><b> </b><b>your </b><b>queries will</b><b> </b><b>be tested against (the schema will stay the</b><b> </b><b>same,</b><b> </b><b>but</b><b> </b><b>the</b><b> </b><b>data</b><b> </b><b>itself</b><b> </b><b>may</b><b> </b><b>be</b><b> </b><b>different).</b><b> </b><b>This</b><b> </b><b>means</b><b> </b><b>when designing your queries, you</b><b> </b><b>must consider edge cases</b><b> </b><b>even</b><b> </b><b>if they</b><b> </b><b>are</b><b> </b><b>not</b><b> </b><b>represented</b><b> </b><b>in this</b><b> </b><b>particular</b><b> </b><b>data</b><b> </b><b>set.</b> 
</p>
<p>
	The script&nbsp;is designed to&nbsp;run against your account&nbsp;on&nbsp;the&nbsp;Engineering&nbsp;IT&nbsp;server&nbsp;(info20003db.eng.unimelb.edu.au).&nbsp;If you want to&nbsp;install the schema on <b>your own</b><b> </b><b>MySQL</b><b> </b><b>Server</b><b> </b><b>installation,</b><b> </b><b>uncomment the</b><b> </b><b>lines</b><b> </b><b>at</b><b> </b><b>the</b><b> </b><b>beginning</b><b> </b><b>of the script.</b> 
</p>
<p>
	<b> WARNING: </b><b><i>Do NOT</i></b><b><i> </i></b><b><i>disable </i></b><b>only_full_group_by</b><b> </b><b><i>mode when completing this as</i></b><b><i>signment</i></b><i>.</i><i> </i><i>This mode</i><i> </i><i>is</i><i> </i><i>the default and is turned on in</i><i> </i><i>all</i><i> </i><i>default installs</i><i> </i><i>of</i><i> </i><i>MySQL</i><i> </i><i>workbench,</i><i> </i><i>and</i><i> </i><i>we’ve</i><i> </i><i>added</i><i> </i><i>a</i><i> </i><i>line</i><i> </i><i>to</i><i> </i><i>the</i><i> </i><i>top</i><i> </i><i>of </i><i>slarc.sql to turn it on every</i><i> </i><i>time you</i><i> </i><i>run</i><i> </i><i>the script</i><i> </i><i>in</i><i> </i><i>case</i><i> </i><i>you</i><i> </i><i>disable</i><i> </i><i>it!</i><i> </i><i>You</i><i> </i><i>can</i><i> </i><i>check</i><i> </i><i>whether i</i><i>t</i><i> </i><i>is</i><i> </i><i>turned</i><i> </i><i>on</i><i> </i><i>using</i><i> </i><i>the command `</i><b>SELECT &nbsp;@@sql_mode</b><b> </b><b>、; </b><i>The command shoul</i><i>d return a string</i><i> </i><i>containing </i><span>ONLY_FULL_GROUP_BY </span><i>or </i><span>ANSI</span><i>.</i><i> </i><b><i>When testing, our test server</i></b><b><i> </i></b><b><i>WILL have this</i></b><b><i> mode turned on, and if</i></b><b><i> </i></b><b><i>your</i></b><b><i> query</i></b><b><i> </i></b><b><i>fails due to this, you</i></b><b><i> </i></b><b><i>will lose marks.</i></b> 
</p>
<p>
	<strong>The SQL Tasks</strong> 
</p>
<p>
	<i>Please pay special attention to the pen</i><i>alties listed</i><i> </i>[].
</p>
<p align="justify">
	In this section are&nbsp;listed&nbsp;10 questions for you to&nbsp;answer.&nbsp;Write&nbsp;one&nbsp;(single)&nbsp;SQL&nbsp;statement&nbsp;per&nbsp;question.&nbsp;Each&nbsp;statement&nbsp;must end with a semicolon&nbsp;(;). Subqueries&nbsp;and&nbsp;nesting&nbsp;are&nbsp;allowed within&nbsp;a <b>single</b><b> </b>SQL&nbsp;statement –&nbsp;however, you&nbsp;may&nbsp;be&nbsp;penalised for writing overly complicated SQL&nbsp;statements.
</p>
<p>
	<b> </b><b>WARNING:</b><b> </b><b>DO</b><b> </b><b>NOT</b><b> </b><b>USE VIEWS (or ‘WITH’ stateme</b><b>nts/common table expressions) OR VARIABLES to</b><b> </b><b>answer</b><b> </b><b>questions.</b><b> </b><b>Penalties apply.</b>
</p>
<p>
	? <strong>The Questions</strong> 
</p>
<p>
	1. &nbsp;&nbsp;&nbsp;List aII IMDB movies which&nbsp;contain&nbsp;no&nbsp;MetaCritic&nbsp;reviews. Your&nbsp;query&nbsp;shouId&nbsp;return&nbsp;resuIts&nbsp;of the form&nbsp;(<b>IMDBMovieID,</b><b> </b><b>MovieTitle</b>). <b>(1</b><b> </b><b>mark)</b> 
</p>
<p>
	2. &nbsp;&nbsp;&nbsp;Find the NetfIix movie with the most&nbsp;recent&nbsp;review. Assume there are&nbsp;no ties: onIy&nbsp;one&nbsp;is the&nbsp;most&nbsp;recent.&nbsp;Your query shouId return one row (<b>NetflixMovieID,</b><b> </b><b>MovieTitle, TimeOfMostRecentRating</b>). <b>(1</b><b> </b><b>mark)</b> 
</p>
<p>
	3. &nbsp;&nbsp;&nbsp;List aII movies&nbsp;rated&nbsp;by&nbsp;MetaCritic source&nbsp;(The Washington&nbsp;Post’that&nbsp;have&nbsp;at&nbsp;Ieast&nbsp;5&nbsp;NetfIix&nbsp;user&nbsp;ratings.&nbsp;Your query shouId return resuIts of the form. (<b>IMDBMovieID,</b><b> </b><b>Netf</b><b>lixRatingCount</b>). <b>(1</b><b> </b><b>mark)</b> 
</p>
<p>
	4. &nbsp;&nbsp;&nbsp;Find the genre whose movies has the highest average Tomatometer score.&nbsp;If there are ties, then you must&nbsp;return aII genres with the highest average. A<u>vg score must be rounded to</u><u> </u><u>1</u><u> </u><u>decimaI. </u>Your&nbsp;query shouId
</p>
<p>
	return resuIts of form. (<b>genre, TomatometerAvgScore</b>), with one row per genre in case of a tie. <b>(2</b><b> </b><b>marks)</b> 
</p>
<p>
	5. &nbsp;&nbsp;&nbsp;List aII MetaCritic scores and sources for fiIms that feature an actor with&nbsp;more than 2 words&nbsp;in their fuII
</p>
<p>
	name (e.g.,“James&nbsp;EarI&nbsp;Jones”, but not“Anya TayIor-Joy”).&nbsp;Do not dupIicate&nbsp;resuIts&nbsp;if&nbsp;muItipIe&nbsp;such&nbsp;actors&nbsp;acted in the same fiIm. Your query shouId return resuIts of the form. (<b>Score</b><b>,</b><b> </b><b>Source,</b><b> </b><b>IMDBTitle</b>). <b>(2</b><b> </b><b>marks)</b> 
</p>
<p>
	6. &nbsp;&nbsp;&nbsp;Find which year has the highest&nbsp;number&nbsp;of&nbsp;(pg’rated&nbsp;movies that&nbsp;have&nbsp;at&nbsp;Ieast&nbsp;one&nbsp;MovieLens tag of
</p>
<p>
	(action_thriIIer’. If there are ties, then you must return aII resuIts. Your query shouId&nbsp;return&nbsp;resuIts&nbsp;of the&nbsp;form. (<b>Year,</b><b> </b><b>MovieCount</b>), with one row per Year in case of a tie. <b>(2</b><b> </b><b>marks)</b> 
</p>
<p>
	7. &nbsp;&nbsp;&nbsp;Find the totaI number of movies that&nbsp;are&nbsp;in&nbsp;IMDB&nbsp;but&nbsp;not&nbsp;in&nbsp;NetfIix&nbsp;(defined as X).&nbsp;SimiIarIy, find the totaI&nbsp;number of movies that are in IMDB but&nbsp;not&nbsp;in&nbsp;MovieLens&nbsp;(defined as Y). Your query&nbsp;shouId&nbsp;return&nbsp;one
</p>
<p>
	row: <b>(X, Y).</b><b> </b><b>(2</b><b> </b><b>marks)</b> 
</p>
<p>
	8. &nbsp;&nbsp;&nbsp;We'II refer to a Metacritic review source that&nbsp;has&nbsp;reviewed at&nbsp;Ieast one&nbsp;movie&nbsp;in <i>each</i><i> </i>Ianguage that
</p>
<p>
	currentIy exists in the IMDB movies Iist as&nbsp;a&nbsp;'gIobaI-reviewsource'.&nbsp;For&nbsp;each gIobaI-reviewsource,&nbsp;evaIuate&nbsp;how&nbsp;their review count, average score, and score standard-deviation (hint: use the STDDEV operation)
</p>
<p>
	varies based on the Ianguage of the movie the source reviewed. <u>Average and StdDev</u><u> </u><u>must</u><u> </u><u>be</u><u> </u><u>ro</u><u>unded to</u> 
</p>
<p>
	<u>1 decimaI pIace.</u> Your query shouId return <b>(globalReviewSource,</b><b> </b><b>language, countReviewsForLanguage,</b><b> avgScoreForLanguage,</b><b> </b><b>popS</b><b>tdDevScoreForLanguage) (3</b><b> </b><b>marks)</b> 
</p>
<p>
	As an exampIe, consider the foIIowing dataset:
</p>
<p>
	<b>imdb_movie</b> 
</p>
<p>
	</p><table class="17" border="1" cellspacing="0">
		<tbody>
			<tr>
				<td width="52" valign="top">
					<p class="15">
						<b><span>id</span></b><span></span> 
					</p>
				</td>
				<td width="64" valign="top">
					<p class="15">
						<b><span>language</span></b><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="52" valign="top">
					<p>
						<span>1</span><span></span> 
					</p>
				</td>
				<td width="64" valign="top">
					<p>
						<span>(EN’</span><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="52" valign="top">
					<p>
						<span>2</span><span></span> 
					</p>
				</td>
				<td width="64" valign="top">
					<p>
						<span>(ES’</span><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="52" valign="top">
					<p>
						<span>3</span><span></span> 
					</p>
				</td>
				<td width="64" valign="top">
					<p>
						<span>(EN’</span><span></span> 
					</p>
				</td>
			</tr>
		</tbody>
	</table>
<p></p>
<p>
	<span><strong>metacritic_review</strong></span> 
</p>
<p>
	<span> 
	</span></p><table border="1" cellspacing="0">
		<tbody>
			<tr>
				<td width="53" valign="top">
					<p class="15">
						<b><span>source</span></b><span></span> 
					</p>
				</td>
				<td width="100" valign="top">
					<p class="15">
						<b><span>imdb_movie_id</span></b><span></span> 
					</p>
				</td>
				<td width="44" valign="top">
					<p class="15">
						<b><span>score</span></b><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="53" valign="top">
					<p>
						<span>NYT</span><span></span> 
					</p>
				</td>
				<td width="100" valign="top">
					<p>
						<span>1</span><span></span> 
					</p>
				</td>
				<td width="44" valign="top">
					<p>
						<span>3</span><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="53" valign="top">
					<p>
						<span>NYT</span><span></span> 
					</p>
				</td>
				<td width="100" valign="top">
					<p>
						<span>2</span><span></span> 
					</p>
				</td>
				<td width="44" valign="top">
					<p>
						<span>5</span><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="53" valign="top">
					<p>
						<span>Variety</span><span></span> 
					</p>
				</td>
				<td width="100" valign="top">
					<p>
						<span>1</span><span></span> 
					</p>
				</td>
				<td width="44" valign="top">
					<p>
						<span>2</span><span></span> 
					</p>
				</td>
			</tr>
		</tbody>
	</table>


Contact Email: Contact@assignmentchef.com