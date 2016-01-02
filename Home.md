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


https://circlecube.com/wp-content/uploads/2008/02/ActionscriptJavascriptCommunication2.html

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
<title>Actionscript Javascript Communication from Circlecube</title>
<script src="https://circlecube.com/wp-content/plugins/kimili-flash-embed/js/swfobject.js" type="text/javascript"> </script>
<script language="javascript">

function recieveTextFromFlash(Txt) {

	document.getElementById('htmlText').value = Txt;

}

</script>
</head>
<body>
<table width="100%" border="0" cellspacing="0" cellpadding="0">
<tr>
<td width="400"><h1>From <a href="http://blog.circlecube.com">CircleCube.Com</a></h1>
<div align="center">Actionscript Javascript
Communication</div>
<form id="form1" name="form1" method="post" action="">
<textarea name="htmlText" id="htmlText" cols="50" rows="15"> </textarea>
<br/>
<input type="button" name="sendToFlash" id="sendToFlash" value="Send Text To Flash" onclick="getElementById('flash').sendTextFromHtml(htmlText.value); document.getElementById('htmlText').value = ''"/>
</form>
Return to the post: <br/>
<a href="http://blog.circlecube.com/2008/02/01/actionscript-javascript-communication/">http://blog.circlecube.com/2008/02/01/actionscript-javascript-communication/</a></td>
<td>
<script type="text/javascript">



var flashvars = false;

var params = {};

var attributes = {

  id: "flash",

  name: "flash"

};



swfobject.embedSWF("ActionscriptJavascriptCommunication.swf", "swf", "450", "450", "9.0.0","expressInstall.swf", flashvars, params, attributes);



</script>
<div align="left" id="swf">
 
</div></td>
</tr>
</table>
</body>
</html>

<input type="file" accept=".jpg, .png, .jpeg, .gif, .bmp, .tif, .tiff|images/*">