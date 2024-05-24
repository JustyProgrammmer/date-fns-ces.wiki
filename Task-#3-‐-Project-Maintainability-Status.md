
Evaluation:

| Issue | Issue Name |     documentation     |  source code | community support | Feedback from maintainers |
|:----------|:----------:|:---------------------:|:-------------:|:-------------:|:-------------:|
| [#3428](https://github.com/JustyProgrammmer/date-fns-ces/wiki/Task-%232-%E2%80%90-Issue-%233428) | Problem with isMatch function | 4 | 5 | 5 | 4 |
| [#3763](https://github.com/JustyProgrammmer/date-fns-ces/wiki/Task-%233-%E2%80%90-Issue-%233763) | Fix the parseISO function | 4 | 5 | 5 | 5 |
| [#3594](https://github.com/JustyProgrammmer/date-fns-ces/wiki/Task-%234-%E2%80%90-Issue-%233594) | Fix the addYears function | 4 | 5 | 5 | 5 | 

# Considerations:

Below we present the main considerations regarding the issue resolution process for contribution to the open source project commonly called date-fn.

We will divide the page into three sections which will cover each issue worked on in this journey.

We will present considerations and suggestions about the following points:

- Documentation;
- Source code;
- Community support;
- Feedback from maintainers.

## Description of the notes presented

### Documentation

The date-fn library documentation is relatively good and complete, however, despite this, it also contains outdated information, which can negatively influence developers when using it in their projects or in contributing or fix issue scenarios in the library. For this reason, the maximum rating was not given for the **Documentation** artifact related to the **parseISO function, addYears function and isMatch function**.

*As a recommendation or feedback, the suggestion would be to apply more efforts in the organization and updating of tasks related to **documentation** so that it is simpler to receive updates/contributions from internal and external parties, so that the documentation is increasingly updated improving the developers' experience.*

### Source code

The score for this session receives a maximum rating feedback **(score: 5/5)** because the project source code is very organized, with quality tests and good software development practices.

### Community support

The community is very active and interested, which helps and facilitates the entry of new members to the project, thus contributing to the growth of the community and the project itself **(score: 5/5)**.

### Feedback from maintainers

This artifact also receives a **score of 5/5,** since after the issue was submitted, after a few days feedback and recommendations were given for at least 2 issues, to proceed with its resolution. In this way, the date-fn team values the effort of contributors and this is a positive point.

## **More recommendations**

Facilitate the project setup process for development tests:

- In addition to setup in React, also provides setups in other popular libs and frameworks;
- Avoid deviating too much from the standard and try to faithfully implement some of the definitions and specifications provided by standardization like Parse ISO **8601 standard**.
    
    **Example**: ParseISO Standard only supports dates in the full format (ex: YYYY/MM/DDTHH:mm:ss.sssZ) or partial (ex: YYYY). However, date-fn adds some behaviors such as support for dates as parameters in a two-digit numbers string ex: 22, 99 or 10, often this format comes without context, which can confuse the developer as to which of the components it refers to (year, month or day?). In this case, it would be much simpler to accept only entries in full date or dates that present at least the year with 4 digits ex: 2022, 2000, 1895;