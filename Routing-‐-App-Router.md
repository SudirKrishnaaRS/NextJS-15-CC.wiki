![image](https://github.com/user-attachments/assets/ad0ce8cf-4edc-4918-8ea7-3fe7edbbef59)

## Basic Files

`page.tsx` : 
* Consists of the JSX/TSX responsible for the UI

`layout.tsx` : 
* Layouts allow you to define Ul that is shared between multiple pages 
* Useful for elements like headers, footers, or navigation menus that you want to appear consistently across different routes
* When navigating between pages that share a layout, only the page components update - the layout doesn't re-render 
* This leads to improved performance and a smoother user experience 
* They also help reduce code duplication and improve the overall structure of your project


## Basic Route

**Folder Structure** : `App -> about (Folder) -> page.tsx (file)`

![image](https://github.com/user-attachments/assets/090c5b76-54cd-4da4-b37f-aef13c270863)

**Route** : `/about`

![image](https://github.com/user-attachments/assets/42150d98-c79d-4e24-8010-91cdb3c15802)


## Nested Route

**Folder Structure** : `App -> blog (Folder) -> first-post (Folder) -> page.tsx (file)`

![image](https://github.com/user-attachments/assets/ff10cf36-508b-4dfb-a3be-aeaa3347fb58)

**Route** : `/blog/first-post`

![image](https://github.com/user-attachments/assets/a415241d-c055-4617-9e3d-b20253554e14)

## Dynamic Route

> ### Symbol: `[  ]`

**Folder Structure** : `App -> products (Folder) -> [id] (Folder) -> page.tsx (file)`

![image](https://github.com/user-attachments/assets/eef5cd28-1ace-4931-8e0b-9ded18db3bb3)

**Route** : `/products/macbook`

![image](https://github.com/user-attachments/assets/03f0ee2d-ee9b-42a9-9bde-673f16a76a4c)

**Accessing the URL params from a dynamic route** : 

![image](https://github.com/user-attachments/assets/c7d780d9-6e10-47a6-8015-51f5679dd921)

## Categorise/Group related Routes (without affecting routing functionality)

> ### Symbol: `(  )`

**Folder Structure** : `App -> (auth) (Folder)`

 `-> login (Folder) -> page.tsx (file)`
                                             
 `-> register (Folder) -> page.tsx (file)`

 `-> forgot-password (Folder) -> page.tsx (file)`

![image](https://github.com/user-attachments/assets/14c2ab14-bf01-431f-a4af-fe5157795c85)

**Route** : 

`/register`

![image](https://github.com/user-attachments/assets/cbfc5da1-5537-4804-80d5-a972258874b5)

`/login`

![image](https://github.com/user-attachments/assets/b325a574-e92d-4c0e-bdc5-6a286957cb29)

`/forgot-password`

![image](https://github.com/user-attachments/assets/87b00b70-6bb4-40b7-8849-d10e3f225452)

> NOTE: auth will not be part of the route as this helps in codebase maintenance to categorise/Group related Routes

## `<Link>` 

![image](https://github.com/user-attachments/assets/4e7eaa6f-eca9-4dd4-942e-477ec765d2ed)

![image](https://github.com/user-attachments/assets/3e919a76-c1e9-40cb-bcf1-08020e0a5b5b)

## `usePathname()` hook - Determine the current pathname to apply the `active` style-class

The below example shows how to apply active styles based on the current URL pathname using **Tailwind CSS**
![image](https://github.com/user-attachments/assets/99e0e84f-a640-4ffb-8ac7-3af85fb3b13e)

## `useRouter()` hook - Programaticaly handle route 

![image](https://github.com/user-attachments/assets/f31b744b-0039-4b4e-9ed6-5ada9808f43d)

![image](https://github.com/user-attachments/assets/4e0856b6-7157-4c96-b60d-2bae5bda98fd)

On click of `Go Home` button navigates to the home page

![image](https://github.com/user-attachments/assets/f01edd91-0ae0-4765-99bd-85205d4f1548)



