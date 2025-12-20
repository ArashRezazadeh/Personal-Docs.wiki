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

      const pickerValue: Dayjs | null = value
        ? dayjs(value, "YYYY/MM/DD")
        : null;
      return (
        <>
          <JalaliLocaleListener />
          <JalaliDatePicker
            value={pickerValue}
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

```