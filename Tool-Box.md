# Javascript :

## replacePersianWithLatin: 

```js 
const replacePersianWithArabic = (str = "") => {
  return str
    ?.replaceAll(/۰/g, "0")
    .replaceAll(/۱/g, "1")
    .replaceAll(/۲/g, "2")
    .replaceAll(/۳/g, "3")
    .replaceAll(/۴/g, "4")
    .replaceAll(/۵/g, "5")
    .replaceAll(/۶/g, "6")
    .replaceAll(/۷/g, "7")
    .replaceAll(/۸/g, "8")
    .replaceAll(/۹/g, "9")
    .replaceAll(/ی/g, "ي")
    .replaceAll(/ک/g, "ك");
};
```

## Javascript Module Structure: 
```js
function moduleName() { 
   function funcNo1(text: string): string[] {}
   async funcNo1Async(
    text: string,
  ): Promise<Props> {
    return await someFunc();
  }

  return {
    funcNo1,
  };
}
```


# Ant Design

## JalaliDatePicker
npm i antd-jalali@v2

```tsx 
import dayjs, { Dayjs } from "dayjs";
import {
  DatePicker as JalaliDatePicker,
  JalaliLocaleListener,
} from "antd-jalali";

const locValue = value ? gregorianYmdToJalaliYmd(value) : null;
      return (
        <>
          <JalaliLocaleListener />
          <JalaliDatePicker
            // value={locValue}
            onChange={(value: any, dateString: string) => {
              const d: Date = value.toDate(); // or value.$d

              const yyyy = d.getFullYear();
              const mm = String(d.getMonth() + 1).padStart(2, "0");
              const dd = String(d.getDate()).padStart(2, "0");

              const gregorian = `${yyyy}/${mm}/${dd}`;

              onChange(gregorian, dateString);
            }}
          />
        </>
      );

function gregorianYmdToJalaliYmd(greg: string) {
  const [y, m, d] = greg.split("/").map(Number);

  // Create a UTC date to avoid local timezone shifting the day
  const dt = new Date(Date.UTC(y, m - 1, d));

  const fmt = new Intl.DateTimeFormat("en-US-u-ca-persian", {
    year: "numeric",
    month: "2-digit",
    day: "2-digit",
    timeZone: "UTC",
  });

  const parts = fmt.formatToParts(dt);
  const yy = parts.find((p) => p.type === "year")?.value;
  const mm = parts.find((p) => p.type === "month")?.value;
  const dd = parts.find((p) => p.type === "day")?.value;

  return `${yy}/${mm}/${dd}`; // e.g. 1404/09/11
}

```