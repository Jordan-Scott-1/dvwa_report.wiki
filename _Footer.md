**DVWA Setup for Windows 11 (Private Network) **
1. Open OWASP ZAP application 
2. Tools>Options>Network>Local Servers/Proxies 
3. Ensure main proxy address is port 8080 (Note: this port must be different than 
XAMPP’s Apache) 
4. Tools>Options>Network>Server Certificates 
5. Save certificate  
1. Open Firefox 
2. Settings 
3. Search: Certificates 
4. View Certificate 
5. Click on Authorities tab 
6. Import your zap_root_ca.cer 
7. You will be prompted with:  
8. Check both boxes and select OK 
9. Settings>Network Settings  
10. Manual Proxy Configuration: Yes 
11. Http Proxy: localhost, Port: 8080 
12. Also use this proxy for HTTPS: Yes 
13. Navigate to https://localhost/DVWA 
14. Select accept risk and proceed 
15. Https is now enabled for DVWA 
Optional:  
1. Go to System>Settings>Network and Internet>Proxy>Manual Proxy Server>Set Up 
2. Use a proxy Server: On 
3. Proxy IP address: localhost, Port: 8080 
4. Click Save (all Port traffic will be tracked by OWASP Zap now)  
a. Note: Make sure to turn off the manual proxy when you are done scanning 
with ZAP, Otherwise, most browsers will not allow you to navigate outside of 
localhost 
1. Go to Zap  
2. Tools>Authentication Tester 
3. Enter login information: 
4. Select the browser that you set up your manual proxy with 
5. Click Test 
6. Status should say “Passed” 
7. Go to left side of app 
8. Double click on Authentication Test 
9. Go to Exclude from context 
10. Click add 
11. Enter the following URLs one at a time:  
12. Just to be safe click on export and save 
13. Click Ok 
14. Double check steps 7,8 (if exclusions are not there, import the file saved from step 
11) 
15. Scroll up to “exclude from spider”, import your excluded URLs, do the same for 
Exclude from scanner” and “exclude from proxy. This will ensure that the active and 
spider scans won’t accidentally harm DVWA 
16. Right Click on Authentication Test 
17. Select Spider  
18. Start Scan 
19. Wait for Scan to complete (The traditional and ajax spiders will map out DVWA's 
layout in order to make the credentialed scan more comprehensive) 
20. Right click on Authentication Test 
21. This time, Select Ajax spider 
22. Start scan 
23. Under sites, you will notice that there are numerous URLs. Using control and click 
select ALL of the websites that are NOT a part of localhost or it’s subfolders 
24. Right click on the selected sites go to Exclude from>Spider 
25. Right click again on the selected sites go to Exclude from>Scanner 
26. Right click one more time on the selected sites go to Exclude from>Proxy: 
27. Right click on Authentication Test 
28. Select Ajax Spider 
29. Put in the information:  
30. Click Start Scan 
31. Once scan is complete, click on Alerts click the delete all alerts icon (This will clean 
up all irrelevant flags towards the application): 
32. Click OK 
33. Double click on Authentication Test  
34. Go to include in Context 
35. Highlight the localhost URL and click modify 
36. Enter the URL: “https//localhost/DVWA/.*” (yes include the period and wildcard) 
37. Right-Click on Authentication Test Under Contexts 
38. Select Active Scan  
39. For User Select Admin 
40. Go to File Explorer> C:\xampp\htdocs\DVWA\config 
41. Open “config.inc.php” in VS or VSCODE 
42. Scroll to line 33 and set the security level to the desired level: 
43. Save changes 
44. Reset Apache and Mysql in XAMPP 
45. Go back to ZAP (ensure Recurse and Show advanced options are checked) 
46. Click Input vectors tab and enable your desired injectable targets 
47. Click Policy tab to adjust the strength of Alert and Attack Thresholds: 
48. Once scan is finished click on Report tab at top of application and then click 
generate report and then save the scan report html page 
49. Repeat scans at different DVWA security levels (see steps: 34-39)

**Upload **

Low: Purely relies on trust, contents of file are not checked. 
![image_2024-04-06_135431802](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/e0988480-3052-4832-a540-0d417ce9d858)

Medium: Will check for the reported file-type from the client. (only images can be uploaded)
![image_2024-04-06_135649293](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/cb36ec60-8f27-4387-9fa2-ad6cb06c0adc)

High: Will resize the image as well as check the file type.
![image_2024-04-06_135821050](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/86a41979-d48b-478e-a1fa-bb3d52ff2540)

Impossible: Will do all the above as well as strip any non-image code from the file
***

**Weak_id: **
	
Low: The ID is easy to predict and likely doesn’t change                                 
![image_2024-04-06_140059474](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/a2b0fd77-a8fc-4fc1-92dc-f26ec9588f16)

Medium: ID still is somewhat random at appearance, but there is a pattern if looked closely         
![image_2024-04-06_140724393](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/5240bbd5-784d-48b2-9b51-11cb978b2fa8)

High: Extra flags of protection on the ID, and value's are more random
![image_2024-04-06_141245019](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/03c442e6-5991-4e1c-80a8-8ba65b6ef6b9)

Impossible: ID is tied to the domain on top of randomization, adding further protection.
![image_2024-04-06_141418090](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/a41851f3-64ba-4f37-8f6b-5ce06cf30b4d)

***

**Auth Bypass (Authentication Bypass)**
A vulnerability that allows an attacker to circumvent the authentication process of a web application or system, gaining unauthorized access to functionalities or data that are supposed to be restricted. This can occur due to flaws in the logic used to validate user credentials or session management.

* Low: This level does not contain any specific security measures or checks related to authentication bypass. 

* Medium: 
> * Original Code: ![auth_bypass_med](https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/2b5f901d-95af-4fa6-81bb-88de44add4e8)
> * Explanation: This code checks if the current user is not an admin and, if so, returns an HTTP 403 Forbidden response. It's a basic form of role validation that prevents non-admin users from accessing certain functionalities. The introduction of this check prevents non-admin users from accessing from accessing the page. 
> * Alternative Code: ![auth_bypass_med_alt](https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/b7efe62c-5e3f-46a4-bde0-3e3a8b4eeef0)
> * Explanation: This alternative is also insecure because session variables can be manipulated if the application is vulnerable to session fixation or hijacking.

* High: No changes made from Medium

* Impossible: No changes made from High

***

**Brute Force**
A type of attack that systematically checks all possible passwords or keys until the correct one is found. This vulnerability occurs when an application does not implement rate limiting or account lockout mechanisms after several failed authentication attempts.

* Low: 
> * Original Code: ![brute_low](https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/f7a64715-0d80-4714-aba2-62521bb902e5)
> * Explanation: Uses insecure MD5 hashing for passwords. No mechanism to prevent brute force attacks.
>
> * Alternate Code: ![brute_low_alt](https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/ed76c7fa-ae38-438c-8efb-f3f5f8966e60)
> * Explanation: Uses insecure sha1 hashing with no rate limiting.

* Medium:
> * Original Code: ![brute_med](https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/eded537d-1c51-44b6-8055-2c7584d47dee)
> * Explanation: Introduces a delay (sleep(2);) on failed login attempts to slow down brute force attacks but remains limited in effectiveness.
>
> * Alternate Code: ![brute_med_alt](https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/50833a91-4614-4ecc-a9b5-0ab20d290492)
> * Explanation: Implements a client-side delay with JavaScript, which can be easily bypassed by attackers.


* High: 
> * Original Code: ![brute_high](https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/a62a73eb-5dbe-4668-bfcb-87d9db9f363f)
> * Explanation: Implements a randomized delay on failed logins to further deter brute force attempts, adding unpredictability to the delay mechanism.
>
> * Alternate Code: ![brute_high_alt](https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/08026acd-72ed-4aa7-b070-3b63a64b3cbb)
> * Explanation: Adds a CAPTCHA after a few failed login attempts. While CAPTCHAs can slow down automated brute force attacks, they don't prevent targeted attempts and can be bypassed with advanced CAPTCHA-solving services.

* Impossible:
> * Original Code: ![brute_imp](https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/7518fa57-93cc-4d52-b6e9-1fb4a9e91b40)
> * Explanation: Incorporates an account lockout mechanism, significantly increasing the difficulty of performing a successful brute force attack by locking the account after a defined number of failed attempts.
>
> * Alternate Code: ![brute_imp_alt](https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/eb91a77c-c52c-4aa2-a8f1-bb0627ade649)
> * Explanation: Uses a simplistic implementation of time-based one-time passwords (TOTP) without considering user experience or backup codes, which could lock legitimate users out if not properly set up.

***

**CSRF (Cross-Site Request Forgery)**
An attack that forces an end user to execute unwanted actions on a web application in which they're currently authenticated. CSRF exploits the trust a web application has in the user's browser.

* Low:
> * Original Code: <img width="567" alt="csrf_low" src="https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/de7e3dea-43e0-46bc-88e5-7cd0e09582f6">
> * Explanation: At the low security level, the code directly processes the password change request without any CSRF protection, making it vulnerable to CSRF attacks. There is no CSRF token check or any other form of verification to ensure that the request originated from the user’s own actions.

* Medium:
> * Original Code: <img width="567" alt="csrf_med" src="https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/f9c0a471-3930-4efc-849f-17593e2ac78b">
> * Explanation: The medium level introduces a check against the HTTP referer to mitigate CSRF, but this is still not robust because referer headers can be spoofed. The lack of a secure CSRF token means that the protection is incomplete.

* High:
> * Original Code: <img width="547" alt="csrf_high" src="https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/67e2798f-d2db-4c5b-9afe-a4c997955488">
> * Explanation: The high security level correctly implements CSRF tokens, checking a token passed with the request against one stored in the session. This effectively mitigates CSRF by ensuring that requests are authenticated and authorized explicitly with tokens that are difficult to forge.

* Impossible:
> * Original Code: <img width="534" alt="csrf_imp" src="https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/81092d70-5e2e-4c5b-b369-afbb5b9135c4">
> * Explanation: The impossible level enforces the use of CSRF tokens strictly, ensuring every critical request, like changing passwords, is accompanied by a valid CSRF token. This level also introduces checks against the current password, adding a layer of security that prevents unauthorized changes even if a CSRF attack was successful.

***

**File Inclusion**
A vulnerability that occurs when a script includes files without properly sanitizing the input. This can lead to Local File Inclusion (LFI) or Remote File Inclusion (RFI), allowing attackers to execute arbitrary PHP code or include malicious files.

* Low:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* Medium:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* High:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* Impossible:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation:  

***

**File Upload**
When a web application allows the uploading of files without properly validating their size, type, or content. This can lead to the execution of malicious scripts or code on the server or other users' browsers.

* Low:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* Medium:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* High:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation:  

* Impossible:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 
***

**Insecure CAPTCHA**
A flaw in the CAPTCHA implementation that makes it easier for automated bots to bypass the CAPTCHA verification, leading to spam, automated registrations, or brute force attacks.

* Low:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation:  

* Medium:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* High:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* Impossible:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

***

**SQL Injection**
Refers to vulnerabilities within JavaScript code or its environment. While not a vulnerability in itself, insecure JavaScript practices can lead to a range of issues, including Cross-Site Scripting (XSS), sensitive data exposure, and client-side logic manipulation.

* Low:
> * Original Code: <img width="559" alt="sqli_low" src="https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/6a740004-7cc1-444f-9c19-3abc37c157a2">
> * This snippet directly takes user input from the id request parameter and interpolates it into an SQL query. This query is then executed to fetch user data from the database.
> * The lack of input validation or sanitization allows an attacker to manipulate the id parameter to inject malicious SQL code. For example, an attacker could provide an id value that alters the query to leak database information or manipulate data, leading to a full compromise of database integrity.

* Medium:
> * Original Code: <img width="558" alt="sqli_med" src="https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/31e5631e-d677-408e-baed-8d659caefe68">
> * The code now includes a step to escape special characters in the id variable using mysqli_real_escape_string before inserting it into the SQL query. This is intended to prevent special SQL characters from altering the query's structure.
> * While this method helps prevent some forms of SQL Injection by escaping potentially dangerous characters, it is not foolproof. The proper approach to completely mitigate SQL Injection vulnerabilities is the use of prepared statements, which ensure that user inputs cannot interfere with the query structure.


* High:
> * Original Code: <img width="562" alt="sqli_high" src="https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/8319699d-cf8a-4dfe-9c2b-3a16ac604186">
> * The high security level script retrieves the user ID from session data, which is presumed safe since it's not directly supplied by user input via request parameters at this level. This mitigates some common attack vectors where user input is manipulated.
> * Although using session data can reduce the risk of SQL Injection by not directly exposing parameters to user manipulation, the ultimate protection against SQL Injection—using prepared statements—is still not applied. The query directly includes a variable ($id) in its SQL string, which could be vulnerable if session data were somehow compromised or mishandled.

* Impossible:
> * Original Code: <img width="564" alt="sqli_imp" src="https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/53252252-e5e6-4a21-b4f0-2843afed5546">
> * This code first ensures that the input is numeric, converting it to an integer. It then prepares an SQL statement using placeholders for inputs, which is the safest way to handle SQL queries. The input parameter ($id) is securely bound to the query, ensuring that it is treated purely as data, not executable code.
> * By using prepared statements, this code ensures that the SQL execution environment treats user inputs as literals rather than executable parts of the SQL statement, effectively nullifying SQL Injection attacks.

***

**Open HTTP Redirect**
A vulnerability where an application accepts untrusted input that could cause the web application to redirect the request to a URL contained within untrusted input. This can lead to phishing attacks or the redirection to malicious sites.

* Low:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* Medium:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* High:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* Impossible:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

***

**SQL Injection (Blind)**
A type of SQL Injection attack that asks the database true or false questions and determines the answer based on the application's response. This attack is used when the attacker is unable to see the result of an attack directly.

* Low:
> * Original Code: ![blind_low](https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/776c0695-1efb-40fd-8aff-8f44ffd84050)
> * The SQL query directly incorporates user input from the id parameter without any sanitization or validation. This approach is vulnerable to Blind SQL Injection because an attacker can manipulate the id input to probe the database structure and behavior indirectly, even if they don't see data directly.

* Medium:
> * Original Code: ![blind_med](https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/75211405-0300-4712-9757-bbcf4f087659)
> * The input is sanitized using mysqli_real_escape_string which escapes special characters. However, this only partially mitigates SQL Injection risks because more sophisticated SQLi techniques might still exploit logical flaws.

* High:
> * Original Code: ![blind_high](https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/db10bfd4-8933-4c94-b013-4cba00c796a0)
> * The code at the high level attempts to introduce a delay (sleep) randomly, which can be used by attackers to confirm or deny hypotheses about the database (a technique used in time-based Blind SQL Injection).

* Impossible:
> * Original Code: ![blind_imp](https://github.com/Jordan-Scott-1/dvwa_report/assets/97629044/123787a5-dc54-42b6-855e-97f23ad902b0)
> * Uses parameterized queries (prepared statements), which are immune to SQL Injection, including Blind SQLi. This level ensures that user input cannot alter the query structure as input is treated purely as data.

***

**Weak Session IDs**
A vulnerability where session IDs are not generated using a secure enough mechanism, making them predictable or easily guessable. This can lead to session hijacking attacks.

* Low:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* Medium:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* High:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* Impossible:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

***

**XSS (Cross-Site Scripting) - DOM**
A type of XSS where the attack payload is executed as a result of modifying the DOM "environment" in the victim’s browser used by the original client-side script, so that the client-side code runs in an "unexpected" manner. That is, the page itself (the HTTP response that is) does not change, but the client-side code contained in the page executes differently due to the malicious modifications that have occurred in the DOM environment.

* Low:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* Medium:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* High:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* Impossible:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

***

**XSS (Cross-Site Scripting) - Reflected**
A vulnerability that occurs when an application includes some unescaped user input in its output, allowing an attacker to craft a URL that, when visited by another user, will execute malicious scripts in the user's browser under the domain of the application.

* Low:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* Medium:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* High:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* Impossible:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

***

**XSS (Cross-Site Scripting) - Stored**

Occurs when a web application gathers input from a user which might be malicious, then stores that input in a data store for later use. The input is then displayed to users in a web page without being checked for malicious content.

* Low:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* Medium:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* High:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 

* Impossible:
> * Original Code: ENTERIMAGEHERE
> * Explanation:
>
> * Alternate Code: ENTERIMAGEHERE
> * Explanation: 













