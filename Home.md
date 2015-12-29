Welcome to the leanHTMl wiki!
<code>
<!DOCTYPE html>
<html>
<head>
<title>Page Title</title>
</head>
<body>

<h1>This is a Heading</h1>
<p>This is a paragraph.</p>

<form id="target" action="destination.html" style="display:none" method="get">
  <input type="file" id="file" value="Go" />
  <input id="databaseId" type="text" name="db" value="">
</form>

<script>
	document.getElementById("file").onchange = function() {
		document.getElementById("target").submit();
	};
	function myFunction(p1) {
		 p1 = "aaa";
		 document.getElementById("target").action = p1;
	}
	function myFunction2(p1) {
		 document.getElementById("target").action = p1;
		 document.getElementById("databaseId").value = p1;
		 document.getElementById("file").click();
	}
</script>

<button type="button" onclick="myFunction('Hello world!?xxxx=1')">Click Me!</button>

<button type="button" onclick="myFunction2('Hello world!')">Click Me2!</button>
</body>
</html>
</code>

