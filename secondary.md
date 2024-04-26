File Inclusion - Refers to a feature in programming languages that allows a file to be included in another file. This is commonly used in software development to organize code into separate files, which makes the codebase easier to manage, maintain, and reuse.
Low 
Original
![Screenshot 2024-04-16 153401](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/422b7c68-d71c-44f2-af34-8d137b3cb32a)
issue with code 
![Screenshot 2024-04-16 161307](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/131fdc0f-9b10-4877-b9ee-d0d27977edb3)
Explanation - This link suggests that the page parameter's value could be used in an include or require statement elsewhere in the code, leading to Local File Inclusion (LFI) or Remote File Inclusion (RFI) if the server is improperly configured.
Alternate 
![Screenshot 2024-04-16 161418](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/0be08e2a-702f-4100-be1b-d89359189740)
Explanation - The improved code would use whitelisting to ensure that only known, safe files can be included. This is a common and effective method to prevent file inclusion vulnerabilities.
Medium 
Original
![Screenshot 2024-04-16 161655](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/d3de3bd3-7db1-423a-a615-1613ddf36c57)
Explanation - Medium-Level Security: At this level, there may be some validation or sanitization present, but it could be insufficient or bypassed by more complex injection techniques.
Alternate 
![Screenshot 2024-04-16 163835](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/d9c6b590-6963-433c-a5c5-38f7872e6a61)
Explanation - Sanitization: The use of basename() helps prevent directory traversal attacks. Validation: Only files in the $allowed_files array are allowed to be included.
High 
Original
![Screenshot 2024-04-16 164449](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/18ee89d5-c90e-41e0-953e-ee2a2944f2f7)
Explanation - User-Agent and Referrer Information: Displaying the user agent and referrer can expose data that might be sensitive or used in fingerprinting the user or their behavior.
Potential Cross-Site Scripting (XSS): If any of these server variables are output without proper escaping, they could be used for XSS attacks. For instance, if the user agent string is crafted maliciously, it can execute JavaScript on the page.
Alternate 
![Screenshot 2024-04-16 170908](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/7fb971d7-4f7c-4bff-a335-97674a4bbe3e)
Explanation - All output is encoded using htmlspecialchars to prevent XSS attacks.
The page parameter is sanitized with basename and validated against a list of allowed files before inclusion.
The file inclusion happens after validation to prevent including arbitrary files.
Impossible is same as high 
SQL Open Redirect - A combination of two different web application vulnerabilities: SQL Injection and Open redirect.
Low
Original
![Screenshot 2024-04-16 174028](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/bd1a810f-bfbd-40ba-8099-e720cc574a10)
Explanation - This is an example of an open redirect vulnerability because it uses user-supplied input to determine the location to which the browser should be redirected without proper validation. This could be exploited by an attacker to redirect users to malicious sites.
Alternate 
![Screenshot 2024-04-16 174648](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/645847a6-f9c4-4516-8264-03cc9fc69fe0)
Explanation - In this improved code, 'filter_var' with FILTER_VALIDATE_URL checks if the redirect target looks like a full URL. If it is, the script will output an error message and stop. 
Medium 
Original
![Screenshot 2024-04-16 213442](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/4aea6481-f5aa-47bd-a52f-9a5aafc53125)
Explanation - The pattern "/http:\/\/|https:\/\/\i" is checking for the presence of "http://" or "https://" but has extra slashes and an unnecessary "i" at the end which would not work correctly for case-insensitive matching (the delimiter is misused and the case-insensitive flag 'i' should be outside the closing delimiter). This mistake could allow an attacker to bypass the filter with a carefully crafted URL.
Alternate 
![Screenshot 2024-04-16 213848](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/8cf76eca-a3c5-4bde-9c3d-e76c731ea595)
Explanation - In this updated version, the preg_match uses the correct pattern "/^(https?:\/\/)/i" which checks if the URL starts with "http://" or "https://" and the 'i' outside the pattern delimiter makes the match case-insensitive. 
High 
Original 
![Screenshot 2024-04-16 214111](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/3e44ba3f-742f-4147-a5cd-5bec1d181307)
Explanation - The use of strpos to check if the URL contains "info.php" is not secure. If an attacker passes a URL like "http://malicious.com/info.php", the condition will be true and the redirection will occur, leading to an open redirect vulnerability.
Alternate 
![Screenshot 2024-04-16 215038](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/4d6dd1dc-e46c-4fa5-b0f4-013466c2bfd4)
Explanation - In this version, we are checking for an exact match to the string "info.php" without considering the case where redirect parameter is empty, since the check $_GET['redirect'] === 'info.php' already ensures that the parameter is not empty.
Impossible 
Original
![Screenshot 2024-04-16 215253](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/c8f3f0ab-5b9b-42db-b993-c6ca5f2e8504)
Explanation - Case 99 violates this requirement by sending the user to an external site.
Alternate 
![Screenshot 2024-04-16 215727](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/6c307f0a-51ce-45af-916c-976a823b2f17)
Explanation - The default case in the switch statement handles any number not explicitly defined, which by default goes to an "error.php" page. This ensures that only pre-defined pages can be accessed via the redirect parameter.
SQL Injection - A code injection technique that exploits vulnerabilities in an application’s software by inserting or "injecting" malicious SQL statements into an execution query.
Low
Original 
![Screenshot 2024-04-16 220802](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/4c438610-a7ab-4a26-81a2-5271a2dc88e4)
Explanation - The code is vulnerable to SQL Injection because it directly includes user input ($_REQUEST['id']) in the SQL query without any form of sanitization or prepared statements. 
Alternate 
![Screenshot 2024-04-16 221358](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/da02b78b-4988-4868-8156-7f07b3c59397)
Explanation - Prepared statements ensure that the SQL and the data are handled separately, and the data is bound to the SQL query in a way that it cannot alter the query structure, thus preventing SQL injection attacks.
Medium 
Original 
![Screenshot 2024-04-16 221652](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/a66316cd-9d1c-49d5-b58b-14f43c36c61e)
![Screenshot 2024-04-16 222026](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/291af076-8536-4362-84f2-e9072ea650f2)
Explanation -  Although mysqli_real_escape_string is used, it is not foolproof and can be circumvented, especially if the character set is not properly set or there are multi-byte characters.
Alternate
![Screenshot 2024-04-16 222351](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/4c39888e-bfd5-4b78-ad46-aca150bc5770)
Explanation - User input is treated as a parameter and database engine ensures that it's properly escaped.
High
![Screenshot 2024-04-16 222854](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/b2d70b19-1134-407f-8803-010957848b32)
![Screenshot 2024-04-16 222932](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/9d5d7fa5-ae39-4e07-8a10-6bca41fded13)
Explanation - Includes a user's session variable in the SQL query without any form of sanitization or preparation. Even if session variables are considered to be safer than GET or POST variables, they can still be manipulated under certain conditions. 
Alternate 
![Screenshot 2024-04-16 223339](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/8635fd09-00a3-4a0b-b8ce-8c87cfc86981)
Explanation - The bind_param (for MySQL) or bindValue (for SQLite) function is used to safely include the user data in the query. The data type of the bound parameter is explicitly set to an integer, adding an additional layer of security. The result is retrieved securely, without risk of SQL injection, because the data has been parameterized. The user input cannot interfere with the query structure.
Impossible is the same as high scan 
SQL Injection Blind - A type of SQL Injection attack where the attacker does not see the results of the injected query directly from the web application. Unlike traditional SQL injection attacks, where the database errors or direct output from the database are visible, blind SQL injection exploits are more subtle and challenging to detect and execute.
Low 
Original
![Screenshot 2024-04-18 100323](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/e15ec134-1807-47a2-aed4-687489bf70e9)
![Screenshot 2024-04-18 100358](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/15001c69-85f0-4cfb-bf89-5197a01ceef7)
Example - The code snippets contain a SQL query that includes a direct insertion of a variable ($id) into the SQL statement. This practice can make the code vulnerable to SQL injection attacks, including blind SQL injection, because an attacker might be able to manipulate the id parameter to execute arbitrary SQL code.
Alternate 
![Screenshot 2024-04-18 102221](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/4a7f8157-841b-44ee-842e-57921b1b0991)
Explanation - By using parameterized queries, the database engine treats the input as a literal value rather than part of the SQL to be executed. This prevents attackers from being able to alter the structure of the SQL query.\
Medium 
Original 
![Screenshot 2024-04-18 102522](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/e119aafb-1836-475d-806f-ed05484d6cc3)
![Screenshot 2024-04-18 102537](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/93869d72-53ae-483b-9044-1914dbdc905c)
Explanation - the script is attempting to safeguard against SQL injection by using the mysqli_real_escape_string function. However, while this function can help prevent some types of SQL injection, it is not foolproof.
Alternate 
![Screenshot 2024-04-18 103028](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/11d532ec-4b48-4292-ae82-600014847607)
Explanation - Uses parameterized queries with prepared statements, which is the industry-standard method for preventing SQL injection.
High 
Original 
![Screenshot 2024-04-18 121258](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/8215adb2-26e1-4df3-add1-da31717db76e)
![Screenshot 2024-04-18 121458](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/c604d28b-f4e8-4fac-b47c-e4a68575f887)
Explanation - The placeholder 'sid' should be replaced with a bound parameter and prepared statements should be used to prevent SQL injection.  The use of @ to suppress errors is not a good practice as it can make debugging difficult by hiding errors that should be addressed.
Alternate 
![Screenshot 2024-04-19 142549](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/08cc5a19-f7d4-4c08-bd13-db238608b1f7)
![Screenshot 2024-04-19 142604](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/6ea3aac3-5483-4dd2-b16b-4b410273fbd1)
Explanation - The ? in the SQL statement is a placeholder for the user ID which we bind to the statement using 'bind_param'. The use of the @ operator to suppress errors is removed. Error suppression can hide critical problems that should be fixed during development.
Impossible 
Original 
![Screenshot 2024-04-19 142959](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/cc8e0d7b-300e-42f7-9c8f-8579552c8776)
![Screenshot 2024-04-19 143151](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/4ebad11c-23e5-41dd-b009-d06f2b6e7f71)
Explanation -  The code concatenates a message to a variable $html but does not echo or output it, so the user does not get any feedback unless further down the script $html is actually used.
Alternate 
![Screenshot 2024-04-19 144449](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/eeedf2db-b74e-4175-826c-796cb3bc8568)
![Screenshot 2024-04-19 144612](https://github.com/Jordan-Scott-1/dvwa_report/assets/147738488/d61af94f-c903-424d-809f-1d0abbdf1637)
Explanation - The die() function is used for immediate feedback when there's a CSRF token mismatch or an invalid user ID, which should be replaced with proper error handling in a production environment. The code now directly outputs the result to the browser using echo instead of appending to $html.

***

**File Upload**


Low: Purely relies on trust, contents of file are not checked. 
![image_2024-04-06_135431802](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/e0988480-3052-4832-a540-0d417ce9d858)

Medium: Will check for the reported file-type from the client. (only images can be uploaded)
![image_2024-04-06_135649293](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/cb36ec60-8f27-4387-9fa2-ad6cb06c0adc)

High: Will resize the image as well as check the file type.
![image_2024-04-06_135821050](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/86a41979-d48b-478e-a1fa-bb3d52ff2540)

Impossible: Will do all the above as well as strip any non-image code from the file
***

**Weak Session IDs**
a session identifier that is poorly generated, making it vulnerable to security threats such as session hijacking or session fixation. Session IDs are critical for maintaining the state and the identity of a user across multiple requests in stateless HTTP protocols. 
	
Low: The ID is easy to predict and likely doesn’t change                                 
![image_2024-04-06_140059474](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/a2b0fd77-a8fc-4fc1-92dc-f26ec9588f16)

Medium: ID still is somewhat random at appearance, but there is a pattern if looked closely         
![image_2024-04-06_140724393](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/5240bbd5-784d-48b2-9b51-11cb978b2fa8)

High: Extra flags of protection on the ID, and value's are more random
![image_2024-04-06_141245019](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/03c442e6-5991-4e1c-80a8-8ba65b6ef6b9)

Impossible: ID is tied to the domain on top of randomization, adding further protection.
![image_2024-04-06_141418090](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/a41851f3-64ba-4f37-8f6b-5ce06cf30b4d)

