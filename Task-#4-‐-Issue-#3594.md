# Fix the addYears gives different results depending on system timezone. (#3594)

## **Issue Description**

The problem is in the addYears function that can return different years offset depending on the timezone. It should be timezone agnostic for conversion


## **Technologies and versions**

**SO**: Ubuntu 20.04.6 LTS in WSL2 inside Windows 11;

**Language**: Typescript v5.3.3;

**Runtime**: Node.js v20.12.2;

**Package Manager**: npm v10.5.0;

**Lib**: date-fns v3.

## Functioning of the addYears function without the correction

As explained previously in the problem description, the addYears gives different results depending on system timezone.

When system timezone has a negative UTC offset (eg EST) ,

addYears(new Date('2020-02-29T00:00:00.000Z'), 1) returns 2021-03-01T00:00:00.000Z

When the offset is positive eg(NZT),

addYears(new Date('2020-02-29T00:00:00.000Z'), 1) returns 2021-02-28T00:00:00.000Z

## **Adopted Solution**

Our solution updates the function addYears to convert the received date to UTC before performing addition of YEARS.

The diagrams below show the flow before and after the correction.


![img.png](img.png)


## **Source code files**

The files modified to resolve this issue are:

- src/addYears/index.ts - Where the implementation of the **addYears** function is located;
- src/addYears/test.ts - Where the tests are located

## **Fix source code**

To solve the reported problem, we made a change in the addYears function to determine the UTC date before converting.
```tsx
function addYears<DateType extends Date>(
    date: DateType | number | string,
    amount: number,
): DateType {
    const utcDate = new Date(date);
    utcDate.setUTCMonth(utcDate.getUTCMonth() + amount * 12);
    return utcDate as DateType;
}
```

## **Unit tests**
![img_1.png](img_1.png)

## **Result**
![img_2.png](img_2.png)
![img_3.png](img_3.png)

## **Submited Pull Request**

A pull request was submitted on the project’s Github and can be found at [https://github.com/date-fns/date-fns/pull/3783](https://github.com/date-fns/date-fns/pull/3783).