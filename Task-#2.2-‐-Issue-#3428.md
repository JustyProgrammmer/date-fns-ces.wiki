# **Problem with isMatch function [(#3428)](https://github.com/date-fns/date-fns/issues/3428)**

## Issue description

This issue reports a problem with the **[isMatch](https://date-fns.org/v3.6.0/docs/isMatch)** function that should “Return the true if given date is string correct against the given format else will return false.”, as date-fns definition. However, in practice, the string is being converted into a Date with the **[parse](https://date-fns.org/v3.6.0/docs/parse)** function of the library, resulting in wrong returns. 

For the example **isMatch('2023-04-28', 'yyyy-MM-dd')**, the function returns true, and it’s correct because the format matches. 
But for the example **isMatch('2023-04-2', 'yyyy-MM-dd')** it should return false because the string **2023-04-2** doesn’t match with the string format **yyyy-MM-dd** but the date-fns is currently parsing this string into a date using the parse method, converting **2023-04-2** into **2023-04-02**, what can lead to problems if the user accidentally sends a date **2023-04-2** that should be **2023-04-21** for example but something happened, and as this wrong date will return true, the user can create an entire logic using that true, leading to bugs in the application. 

## **Requirements**

* As a user, I want to be able to strictly validate the date string format compared to a given format pattern string.

## **Technologies and versions**

**SO**: Ubuntu 20.04.6 LTS in WSL2 (Windows 11)

**Language**: Typescript v5.3.3

**Runtime**: Node.js v20.12.2

**Package Manager**: npm v10.5.0

**Lib**: date-fns v3.6

## **Source code files**

1. src/isMatchStrictMode/index.ts

2. src/isMatchStrictMode/test.ts

## **Design of the fix**

To fix the issue the easier solution is to add another method that works with more specificity. 
Instead of only checking if the date is valid the method will also check if the format is equal to the date string the user sent and we implemented this by comparing the size of both strings.
This way **2023-04-2** will not match with **yyyy-MM-dd** anymore. It will match with **yyyy-MM-d**.
****As a downsize we removed the possibility of sending a locale format and added in the documentation of the method to use the isMatch method instead if it is the case.

**Actual design:**

![image](https://github.com/JustyProgrammmer/date-fns-ces/assets/63763269/e90f78bb-07a4-41b3-ba04-29a04cdeb3e4)

**Design after changes:**

![image](https://github.com/JustyProgrammmer/date-fns-ces/assets/63763269/2be5b1ab-097c-4792-896d-960de2744925)

The image below shows the difference between using isMatch and isMatchStrictMode.

![image](https://github.com/JustyProgrammmer/date-fns-ces/assets/63763269/1e9a414c-e7c4-4fa6-b3fb-71f9ffaaf237)

## **Changes in the source code**

The solution does not propose a huge change in the source code. To change the **isMatch** the way it was created it would be necessary to change the whole **parse** function, which is not ideal because in some use cases, we want to convert the date the way the **parse** function does now.

So we created a separate function called isMatchStrictMode that has the same structure as **isMatch** but with one step more in the verification, comparing the date string's length with the format string.

![image](https://github.com/JustyProgrammmer/date-fns-ces/assets/63763269/0ca9c763-37c6-4000-a73b-8f85e550cece)

Also, the index.ts changed to export the new feature.

![image](https://github.com/JustyProgrammmer/date-fns-ces/assets/63763269/0e2ff0eb-0ef7-4069-a699-79841e1871d1)

To guarantee the expected behavior and to respect the library contributing guide, several tests were created in isMatchStrictMode.

![image](https://github.com/JustyProgrammmer/date-fns-ces/assets/63763269/40c95dc9-693e-4c11-ad0b-e026df9fa233)

![image](https://github.com/JustyProgrammmer/date-fns-ces/assets/63763269/c0dd78f3-94d0-4126-b6ce-d8f616084d6a)

The change can be observed in the pull request opened in the date-fns library https://github.com/date-fns/date-fns/pull/3779
