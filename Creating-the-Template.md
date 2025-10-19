## Template
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/SOHAMP~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/SOHAMP~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	white-space:normal;}
.xl66
	{vertical-align:middle;
	white-space:normal;}
.xl67
	{color:#0563C1;
	text-decoration:underline;
	text-underline-style:single;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


TestName | Method | URL | Headers | Payload | ExpectedStatus | ExpectedResponseContains | Skip? | GlobalVariableJsonorXMLPath | GlobalVariable | JsonorXML
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
GetUsers | GET | https://jsonplaceholder.typicode.com/users | Content-Type: application/json | aaa | 400 | na | no | na | na | json



</body>

</html>

## Sample Template
### Sample Template without Oauth https://github.com/sohambpatel/QUALITY/blob/main/src/main/resources/api_test_data.xlsx
### Sample Template with Oauth https://github.com/sohambpatel/QUALITY/blob/main/src/main/resources/api_test_data_OauthSample.xlsx

## Tips to Create Flawless Template
1. All the columns are mandatory to fill, if you do not have data to fill into that column, please put na (na in any way like NA, na or Na)
2. URL should be complete URL, which does include base URL + path params + query params
3. Headers section should specify headers with ; (Semi colon) separated
4. DO NOT PUT THE Authorization token in the excel template, its been handled as a part of framework.properties file (https://github.com/sohambpatel/QUALITY/blob/main/src/main/resources/framework.properties)
5. Payload needs to be provided in case of PUT/POST/DELETE
6. Put the expected status code
7. Put the expected respond body (Response body is being verified as contains, meaning relative comparison and not exact comparison.)
8. If you would like to skip any test, update skip? column to yes (yes in any form yes, YES or Yes)
9. If you want to save some global variable from any test response, update GlobalVariableJsonorXMLPath with jsonpath or xmlpath based on the protocol
10. Update the GlobalVariable name to store the value against
11. Provide the value in this JsonorXML based on which protocol that particular test is using
