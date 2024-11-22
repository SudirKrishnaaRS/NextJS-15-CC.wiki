> HINT (V.Easy Concept): In the Client Component, you can use async-await only inside useEffect(), whereas in Server Component you can make the function itself async and then directly await (Refer to the below code files to understand more)

# Data fetching in Client Component

**Folder Structure:**

![image](https://github.com/user-attachments/assets/b2c120b6-ef73-4275-8c9a-e6e338ae35b9)


**Code:** 

![image](https://github.com/user-attachments/assets/aa0b087a-fdef-4daf-9bd4-7c2906301af9)


**Output:**

![image](https://github.com/user-attachments/assets/c09b482f-a019-4ffb-836d-b4e0372a917c)


***

# Data fetching in Server Component

**File Naming:**

> NOTE: below file names are the naming-convention so that NextJS understands and maps the file based on the API fetch status - loading / failure / success

* `page.tsx`    -> Shown when the API data is fetched **successfully**

* `loading.tsx`   -> Shown when an API is **loading**

* `error.tsx` -> Shown when there's an error while fetching an API **fails**


**Folder Structure:**

![image](https://github.com/user-attachments/assets/b5b4b559-3320-4dbb-a1b8-03851d248c2b)


**Code:** 

* `page.tsx` 

![image](https://github.com/user-attachments/assets/4f9eec36-811f-4b77-bd3d-a14447f9afe1)

* `loading.tsx` 

![image](https://github.com/user-attachments/assets/b577d426-cf2b-4f22-93e4-898d13da4957)


* `error.tsx`
![image](https://github.com/user-attachments/assets/f7fe96d6-0d53-4b91-bb70-3433754ceb77)



**Output:**

* **API Success:**

![image](https://github.com/user-attachments/assets/5efa8035-8f8d-4945-a022-0def2c5054bd)


* **API Loading:**

![image](https://github.com/user-attachments/assets/33d28f37-7e7e-4bd2-9f57-a1ba7a00d4de)

 
* **API Error:**

![image](https://github.com/user-attachments/assets/2b845254-755a-455b-b5b8-34d13a64dc6e)


***


# Which is Good for Data Fetching - Client or Server Components?

### Server Component Advantages and UseCase
![image](https://github.com/user-attachments/assets/0ce3a6bd-40ca-42d3-9d95-f5f2513cad9b)

### Client Component UseCase
![image](https://github.com/user-attachments/assets/18e097c3-4142-4a9d-afb2-39bb838d1c9d)
