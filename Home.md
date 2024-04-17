Welcome to the dvwa_report wiki!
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
Explanation - The bind_param (for MySQL) or bindValue (for SQLite) function is then used to safely include the user data in the query. The data type of the bound parameter is explicitly set to an integer, adding an additional layer of security. The result is retrieved securely, without risk of SQL injection, because the data has been parameterized. The user input cannot interfere with the query structure.
Impossible is the same as high scan 

