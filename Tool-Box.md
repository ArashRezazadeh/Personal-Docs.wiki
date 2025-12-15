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