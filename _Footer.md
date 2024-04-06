Upload:

Low: Purely relies on trust, contents of file are not checked. 
![image_2024-04-06_135431802](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/e0988480-3052-4832-a540-0d417ce9d858)

Medium: Will check for the reported file-type from the client. (only images can be uploaded)
![image_2024-04-06_135649293](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/cb36ec60-8f27-4387-9fa2-ad6cb06c0adc)

High: Will resize the image as well as check the file type.
![image_2024-04-06_135821050](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/86a41979-d48b-478e-a1fa-bb3d52ff2540)

Impossible: Will do all the above as well as strip any non-image code from the file



Weak_id:
	
Low: The ID is easy to predict and likely doesn’t change                                 
![image_2024-04-06_140059474](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/a2b0fd77-a8fc-4fc1-92dc-f26ec9588f16)

Medium: ID still is somewhat random at appearance, but there is a pattern if looked closely         
![image_2024-04-06_140724393](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/5240bbd5-784d-48b2-9b51-11cb978b2fa8)

High: Extra flags of protection on the ID, and value's are more random
![image_2024-04-06_141245019](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/03c442e6-5991-4e1c-80a8-8ba65b6ef6b9)

Impossible: ID is tied to the domain on top of randomization, adding further protection.
![image_2024-04-06_141418090](https://github.com/Jordan-Scott-1/dvwa_report/assets/84673700/a41851f3-64ba-4f37-8f6b-5ce06cf30b4d)



