# Fix the parseISO function to display dates with correct years (#3763)

## **Issue Description**

The problem is centered on the way the parseISO function behaves when receiving date parameters in incomplete format in this case two-digit year. Passing these values as years, the final result is a date with incorrect years such as **3000-01-01T00:00:00.000Z** for input **30**, **2300-01-01T00:00:00.000Z** for **23**, and **7500-01-01T00:00:00.000Z** for **75**. The normal behavior would be like **30** ⇒ **0030-01-01T00:00:00.000Z**, that is, a date with year 30.

## **Requirements**

- As a user, i want to be able to pass to the parseISO function, dates in full formats (YYYY-MM-DDTHH:mm:ss) or partial formats (YYYY-MM-DD, YYYY-MM, YYYY);
- As a user, i want to be able to pass dates in partial format (YYYY) to the parseISO function, using one, two or three digits for the year (ex: 20 as an option to 0020, 1 as an option to 0001 or 450 as an option to 0450).

## **Technologies and versions**

**SO**: Ubuntu 20.04.6 LTS in WSL2 inside Windows 11; 

**Language**: Typescript v5.3.3;

**Runtime**: Node.js v20.12.2;

**Package Manager**: npm v10.5.0;

**Lib**: date-fns v3.

## Functioning of the parseISO function without the correction

As explained previously in the problem description, the parseISO function returns dates with incorrect years when the input parameter for the year is passed with just two digits as shown in the image below:

![issue#3763-img3](https://github.com/JustyProgrammmer/date-fns-ces/assets/34056459/c901535d-76b0-4cc5-92c8-9cd3bbc28d49)

Figure 1 - Testing the parseISO function with valid and invalid inputs - without the correction

In the image above, tests were conducted with the inputs 5, 125, 999, and 10000, which return "Invalid Date" as shown in the first session of the output. This means that the library is not sure which date format to use for these inputs.

Additionally, we have a second session which presents results for valid inputs, in this case for the inputs 0001, 0030, 0090, 2014-02-11T11:30:30, which return correct results. **It is noteworthy that in this test the returns are an hour behind the normal date but this does not influence the result due to the universal format**.

And finally, we have the third session, which accepts formats in two digits but returns unexpected results. Input examples: 01, 30, 99, 24, return date results with the year out of the expected *2300-12-31T23:00:00.000Z.*

## ParseISO function working after correction

After the correction, the results for the inputs of the above test were correctly processed as shown in the image below:

![issue#3763-img4](https://github.com/JustyProgrammmer/date-fns-ces/assets/34056459/e8be05dc-98c2-41e8-8332-fef5fa7a0875)

Figure 1 - Testing the parseISO function with valid and invalid inputs - after correction

After the correction, the function started to return dates with the correct year according to the input year format YYYY.

Since for the ISO specification valid partial input/output formats include only YYYY-MM-DD, YYYY-MM, and YYYY, the solution could be to consider years with less than 4 digits as four-digit years, ex: 30 as 0030, 99 as 0099, 560 as 0560 and so on.

In this case, we have for a year input of 24 an output of 0023-12-31T23:46:25.000Z one hour behind the normal date, which would be the same as something close to 0024-01-01T00:00:00.000Z.

## Design of the fix

The main problem with this function was the way it handles the inputs. According to the function's own documentation in **typescript**, date strings should only be represented in full or partial **ISO 8601** format.

![image](https://github.com/JustyProgrammmer/date-fns-ces/assets/34056459/2b36fdd6-0d8b-416b-ac77-b63d2a053670)

## **Understanding the ISO 8601 standard**

The ISO standard helps remove doubts that can result from the various day–date conventions, cultures, and time zones that impact a global operation. It gives a way of presenting dates and times that is clearly defined and understandable to both people and machines.

The `parseISO(string)` function expects a string in the ISO 8601 format as input. The ISO 8601 format is a standard international format for representing dates and times. It is often used in data exchanges between software systems.

The basic ISO 8601 format for a date and time is as follows:

`YYYY-MM-DDTHH:mm:ss.sssZ`

Where:

- `YYYY` represents the year with four digits (for example, 2024);
- `MM` represents the month with two digits (for example, 04);
- `DD` represents the day of the month with two digits (for example, 24);
- `T` is a literal separator;
- `HH` represents the hour of the day with two digits (for example, 18);
- `mm` represents the minutes with two digits (for example, 37);
- `ss` represents the seconds with two digits (for example, 45);
- `.sss` represents the milliseconds with up to three digits (optional);
- `Z` indicates that the date and time are in UTC (Coordinated Universal Time).

### **Full Formats for Function Inputs:**

A full format in ISO 8601 includes **all components of the date and time**, separated by hyphens, colons, and a timezone identifier.

- **Year:** Represented by four digits (for example, "2024");
- **Month:** Represented by two digits (with leading zeros if necessary), ranging from 01 to 12 (for example, "01" for January, "04" for April);
- **Day:** Represented by two digits (with leading zeros if necessary), ranging from 01 to 31 (for example, "01", "30");
- **Hour:** Represented by two digits (with leading zeros if necessary), ranging from 00 to 23 (for example, "09", "19");
- **Minutes:** Represented by two digits (with leading zeros if necessary), ranging from 00 to 59 (for example, "00", "30");
- **Seconds:** Represented by two digits (with leading zeros if necessary), ranging from 00 to 59 (for example, "00", "59");
- **Time zone:** Represented by a valid timezone identifier (for example, "+01:00" for UTC+1, "-03:00" for UTC-3).

**Example of a full format:**

2024-04-24T19:16:00+01:00

### **Incomplete Formats for Function Inputs:**

The `parseISO(string)` function can also accept **incomplete formats** in ISO 8601, as long as they provide enough information to identify the date and time.

- **Year:** *The year is the minimum component that the `parseISO(string)` function can interpret in an incomplete format.*;
- **Year and Month:** The function can infer the day as the first day of the month if not specified;
- **Year, Month, and Day:** The function can infer the time, minutes, and seconds as default values (usually 00:00:00) if not specified;
- **Year, Month, Day, and Hour:** The function can infer the minutes and seconds as default values (usually 00:00) if not specified.

**Examples of incomplete formats:**

- **Year:** "2024";
- **Year and Month:** "2024-04;
- **Year, Month, and Day:** "24 de abril de 2024;
- **Year, Month, Day, and Hour:** "2024-04-24T19".

## **Adopted Solution**

Our solution strictly follows the ISO standard specification presented earlier, so, as very well explained above, in the **incomplete formats for function inputs**, for better clarity in date inference, the minimum component for the parseISO(string) function to infer correct results is the **Year (YYYY)**. In this way the other components can be inferred based on their initial values. Ex: 2024, we will have the month of January and day **1 (1 de janeiro de 2024)**.

The diagrams below show the flow before and after the correction.

**Before the correction:**

![Captura de ecrã 2024-04-25 015242](https://github.com/JustyProgrammmer/date-fns-ces/assets/34056459/ff624459-c2f4-4acc-ae8e-5fe4c6011f0d)

**After correction:**

![Captura de ecrã 2024-04-25 015423](https://github.com/JustyProgrammmer/date-fns-ces/assets/34056459/109fc799-59ba-4138-b8e9-1c38a990d4fa)

In this order of ideas, the solution to the problem consists of sending each string parameter provided by the user following the requirement defined as below:

- *As a user, I want to be able to pass dates in partial format (YYYY) to the parseISO function, using one, two, or three digits for the year (ex: 20 as an option to 0020, 1 as an option to 0001 or 450 as an option to 0450).*

Once the minimum input for the ISO specification is the **Year**, thus, passing it as a number of 1, 2, or 3 digits is a way to simplify how the inputs are passed. In this way, by sending the entry 30 it is now considered as year 0030 thus returning a date with an expected year **0030-01-01T00:00:00.000Z**.

**Why avoid sending years in YY format, for the context of the ISO standard**

Using years in the YY format can lead to ambiguity problems, as due to the lack of context the interpretation of these two digits could represent a day, month or the last two digits of the year and in the case of representing the last two digits of the year, in certain cases there would be even more ambiguity since for a year given as 18, one developer could consider 1918 and another could expect 2018 so using all entries in the YYYY format helps resolve these possible future complications.

Some documentation and tools consider entries 30, 9, 980, …, as completely invalid entries (an example is the test on the link: [Test in Go Lang](https://go.dev/play/p/L8_zo40vNNA) that presents a similar code in **Go** language), however in the [date-fns](https://date-fns.org/) lib for javascript, more flexible but non-standardized (not fully in line with the ISO standard) ways of passing these entries have been implemented.

## **Source code files**

The files modified to resolve this issue are:

- src/parseISO/index.ts - Where the implementation of the **parseISO** function is located;
- src/parseISO/test.ts - Where the tests related to said function are located.

## **Fix source code**

To solve the reported problem, a function was implemented that adds zeros to the left of entry years with less than 4 digits:

```tsx
function addLeadingZeros(year: string) {
  const zerosToAdd = 4 - year.length;

  for (let i = 0; i < zerosToAdd; i++) {
    year = '0' + year;
  }
  return year;
}
```

and it was called inside the **splitDateString** function:

```tsx
function splitDateString(dateString: string): DateString {
  const dateStrings: DateString = {};
  const array = dateString.split(patterns.dateTimeDelimiter);
  let timeString;

  // The regex match should only return at maximum two array elements.
  // [date], [time], or [date, time].
  if (array.length > 2) {
    return dateStrings;
  }

  if (/:/.test(array[0])) {
    timeString = array[0];
  } else {
    dateStrings.date = array[0];

    const date = array[0];
    if (date.length < 4) dateStrings.date = addLeadingZeros(date);
    else dateStrings.date = array[0];

    timeString = array[1];
    if (patterns.timeZoneDelimiter.test(dateStrings.date)) {
      dateStrings.date = dateString.split(patterns.timeZoneDelimiter)[0];
      timeString = dateString.substr(
        dateStrings.date.length,
        dateString.length,
      );
    }
  }

  if (timeString) {
    const token = patterns.timezone.exec(timeString);
    if (token) {
      dateStrings.time = timeString.replace(token[1], "");
      dateStrings.timezone = token[1];
    } else {
      dateStrings.time = timeString;
    }
  }

  return dateStrings;
}
```

**Unit Test Results**

![Captura de ecrã 2024-04-24 220433](https://github.com/JustyProgrammmer/date-fns-ces/assets/34056459/283dfd7b-2656-435f-bc85-dcc59bb5a065)

## **Submit the fix**

A pull request was submitted on the project’s Github and can be found at [https://github.com/date-fns/date-fns/pull/3780](https://github.com/date-fns/date-fns/pull/3780).