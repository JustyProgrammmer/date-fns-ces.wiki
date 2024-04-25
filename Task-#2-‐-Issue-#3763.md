# Fix the parseISO function to display dates with correct years (#3763)

## **Issue Description**

The parseISO function has a problem caused by the way it interprets input parameters in the context of the ISO standard when receiving date parameters in incomplete format, in this case, two-digit year. Passing these values as years, the final result is a date with incorrect years such as **3000-01-01T00:00:00.000Z** for input **30**, **2300-01-01T00:00:00.000Z** for **23**, and **7500-01-01T00:00:00.000Z** for **75**. The normal behavior would be like **30** as input and **0030-01-01T00:00:00.000Z** as a result, that is, a date with year 30, just like it works for inputs like 0020, 0009, 0596 that return dates with these numbers in the year component, ex: 0020 => 0020-01-01T00:00:00.000Z.

## **Requirements**

- As a user, i want to be able to pass to the parseISO function, dates in full formats (YYYY-MM-DDTHH:mm:ss) or partial formats (YYYY-MM-DD, YYYY-MM, YYYY);
- As a user, i want to be able to pass dates in partial format (YYYY) to the parseISO function, using one, two or three digits for the year (ex: 20 as an option to 0020, 1 as an option to 0001 or 450 as an option to 0450);

## Functioning of the parseISO function without the correction

As explained previously in the problem description, the parseISO function returns dates with incorrect years when the input parameter for the year is passed with just two digits as shown in the image below:

![issue#3763-img3](https://github.com/JustyProgrammmer/date-fns-ces/assets/34056459/c901535d-76b0-4cc5-92c8-9cd3bbc28d49)

Figure 1 - Testing the parseISO function with valid and invalid inputs - without the correction

Na imagem acima foram feitos os testes com as entradas 5, 125, 999 e 10000 os quais retornam “Invalid Date” como mostra a primeira sessão do output. Isto significa que a lib não sabe ao certo qual format de data usar nestas entradas.

Adicionalmente temos uma segunda sessão a qual apresenta resultados para entradas válidas no caso para as entradas 0001, 0030, 0090, 2014-02-11T11:30:30 os quais retornam resultados corrects. **De realçar que neste teste os retornos estão a uma hora atrás da data normal porém não influencia no resultado de devido ao format universal**.

E finalmente temos a terceira sessão, a qual aceita os formatos em dois dígitos porém retorna resultados inesperado. Exemplos de entrada: 01, 30, 99, 24, retornam resultandos de datas com ano fora do esperado *2300-12-31T23:00:00.000Z.*

## ParseISO function working after correction

Após a correção os resultados para as entradas do teste acima foram corretamente processados tal como na imagem abaixo:

![issue#3763-img4](https://github.com/JustyProgrammmer/date-fns-ces/assets/34056459/e8be05dc-98c2-41e8-8332-fef5fa7a0875)

Figure 1 - Testing the parseISO function with valid and invalid inputs - after correction

Após a correção, a função passou a retornar datas com ano correto de acordo ao formato de ano de entrada YYYY.

Since for the ISO specification valid partial input/output formats include only YYYY-MM-DD, YYYY-MM, and YYYY, the solution could be to consider years with less than 4 digits as a four-digit year, ex: 30 as 0030, 99 as 0099, 560 as 0560 and so on.

Neste caso, temos para uma entrada de ano 24 uma saída 0023-12-31T23:46:25.000Z uma hora atrás da data normal, que seria o mesmo que algo proximo de 0024-01-01T00:00:00.000Z.

## Design of the fix

O principal problema com esta função foi a formal como ela trata as entradas. De acordo a própria documentação da função em **typescript**, as datas em string devem apenas ser representadas em formato **ISO 8601** completo ou parcial.

![image](https://github.com/JustyProgrammmer/date-fns-ces/assets/34056459/2b36fdd6-0d8b-416b-ac77-b63d2a053670)

### **Entendendo o padrão ISO 8601?**

The ISO standard helps remove doubts that can result from the various day–date conventions, cultures, and time zones that impact a global operation. It gives a way of presenting dates and times that is clearly defined and understandable to both people and machines.

A função `parseISO(string)` espera uma string no formato ISO 8601 como entrada. O formato ISO 8601 é um formato padrão internacional para representar datas e horas. Ele é frequentemente usado em trocas de dados entre sistemas de software.

O formato ISO 8601 básico para uma data e hora é o seguinte:

`YYYY-MM-DDTHH:mm:ss.sssZ`

Onde:

- `YYYY` representa o ano com quatro dígitos (por exemplo, 2024)
- `MM` representa o mês com dois dígitos (por exemplo, 04)
- `DD` representa o dia do mês com dois dígitos (por exemplo, 24)
- `T` é um separador literal
- `HH` representa a hora do dia com dois dígitos (por exemplo, 18)
- `mm` representa os minutos com dois dígitos (por exemplo, 37)
- `ss` representa os segundos com dois dígitos (por exemplo, 45)
- `.sss` representa os milissegundos com até três dígitos (opcional)
- `Z` indica que a data e hora estão em UTC (Tempo Universal Coordenado)

### **Formatos Completos para entradas da função:**

Um formato completo no ISO 8601 inclui **todos os componentes da data e hora**, separados por hifens, dois pontos e identificador de fuso horário.

- **Ano:** Representado por quatro dígitos (por exemplo, "2024").
- **Mês:** Representado por dois dígitos (com zeros à esquerda, se necessário), variando de 01 a 12 (por exemplo, "01" para janeiro, "04" para abril).
- **Dia:** Representado por dois dígitos (com zeros à esquerda, se necessário), variando de 01 a 31 (por exemplo, "01", "30").
- **Hora:** Representada por dois dígitos (com zeros à esquerda, se necessário), variando de 00 a 23 (por exemplo, "09", "19").
- **Minutos:** Representados por dois dígitos (com zeros à esquerda, se necessário), variando de 00 a 59 (por exemplo, "00", "30").
- **Segundos:** Representados por dois dígitos (com zeros à esquerda, se necessário), variando de 00 a 59 (por exemplo, "00", "59").
- **Fuso horário:** Representado por um identificador de fuso horário válido (por exemplo, "+01:00" para UTC+1, "-03:00" para UTC-3).

**Exemplo de formato completo:**

2024-04-24T19:16:00+01:00

### **Formatos Incompletos para entradas da função:**

A função `parseISO(string)` também pode aceitar **formatos incompletos** no ISO 8601, desde que forneçam informações suficientes para identificar a data e hora.

- **Ano:** *O ano é o componente mínimo que a função `parseISO(string)` pode interpretar em um formato incompleto.*
- **Ano e mês:** A função pode inferir o dia como o primeiro dia do mês se não for especificado.
- **Ano, mês e dia:** A função pode inferir a hora, minutos e segundos como valores padrão (geralmente 00:00:00) se não forem especificados.
- **Ano, mês, dia e hora:** A função pode inferir os minutos e segundos como valores padrão (geralmente 00:00) se não forem especificados.

**Exemplos de formatos incompletos:**

- **Ano:** "2024"
- **Ano e mês:** "2024-04"
- **Ano, mês e dia:** "2024-04-24"
- **Ano, mês, dia e hora:** "2024-04-24T19"

## **Solução adoptada**

A nossa solução segue estritamente a especificação do padrão ISO apresentado anteriormente, por isso, tal como explicado muito bem acima, nos **formatos incompletos para as entradas da função**, para uma melhor clareza na inferência das datas, o componente mínimo para que a função parseISO(string) possa inferir resultados correctos é o **Ano (YYYY)**. Deste modo as outras componentes podem ser inferidas com base nos seus primeiros valores. Ex: 2024, teremos o mês de janeiro e o dia **1 (2024-01-01)**.

Os diagramas abaixo mostram o fluxo antes e depois da correção.

**Antes da correção:**

![Captura de ecrã 2024-04-25 015242](https://github.com/JustyProgrammmer/date-fns-ces/assets/34056459/ff624459-c2f4-4acc-ae8e-5fe4c6011f0d)

**Depois da correção:**

![Captura de ecrã 2024-04-25 015423](https://github.com/JustyProgrammmer/date-fns-ces/assets/34056459/109fc799-59ba-4138-b8e9-1c38a990d4fa)

Nesta ordem de ideia, a solução para o problema consiste em enviar cada parâmetro de string fornecido pelo utilizador seguindo o requisito definido como abaixo:

- *As a user, i want to be able to pass dates in partial format (YYYY) to the parseISO function, using one, two or three digits for the year (ex: 20 as an option to 0020, 1 as an option to 0001 or 450 as an option to 0450);*

Uma véz que para a especificação ISO a entrada mínima é o **Ano**, logo, passar o mesmo como um número de 1, 2 ou 3 dígitos, é uma forma de simplificar a maneira como os inputs são passados. Deste modo, ao enviar a entrada 30 a mesma passa a ser considerada como ano 0030 retornando assim uma data com ano esperado **0030-01-01T00:00:00.000Z**.

Algumas documentações e ferramentas consideram as entradas 30, 9, 980, …, como entradas completamente inválidas (um exemplo é o teste no link: **[https://go.dev/play/p/L8_zo40vNNA](https://go.dev/play/p/L8_zo40vNNA)** que apresenta um código semelhante na linguagem **Go**), porém na lib **date-fns** para javascript, implementou-se formas mais flexíveis porém não padronizadas (não totalmente de acordo ao padrão ISO) de passar estas entradas.

## **Source code files**

Os arquivos modificados na resolução desta issue são:

- src/parseISO/index.ts - Onde está localizado a implementação da função **parseISO**;
- src/parseISO/test.ts - Onde estão localizados os testes referentes a referida função.

## **Fix source code**

Para resolver o problema reportado foi foi implementado uma função que adiciona os zeros a esquerda de anos de entradas com menos de 4 dígitos:

```tsx
function addLeadingZeros(year: string) {
  const zerosToAdd = 4 - year.length;

  for (let i = 0; i < zerosToAdd; i++) {
    year = '0' + year;
  }
  return year;
}
```

e a mesma foi chamada dentro da função **splitDateString** no trecho destacado a laranja:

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
    ***if (date.length < 4) dateStrings.date = addLeadingZeros(date);
    else dateStrings.date = array[0];***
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

## **Submit the fix**

A pull request was submitted on the project’s Github and can be found at [https://github.com/date-fns/date-fns/pull/3780](https://github.com/date-fns/date-fns/pull/3780).