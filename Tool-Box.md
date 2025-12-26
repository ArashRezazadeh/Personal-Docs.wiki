# .NET:
## connectionstring and how to check it 

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Server=########;Database=######;User Id=#######r;Password=#####;TrustServerCertificate=true;"
  }
}
```

how to check it in program.cs: 

```C# 
app.MapGet("/check-database", async () =>
{
    try
    {
        // Get connection string from configuration
        var connectionString = app.Configuration.GetConnectionString("DefaultConnection");
        
        if (string.IsNullOrEmpty(connectionString))
        {
            return Results.Problem(
                title: "Configuration Error",
                detail: "Connection string 'DefaultConnection' is not configured in appsettings.json",
                statusCode: StatusCodes.Status500InternalServerError
            );
        }

        // Test the database connection
        using var connection = new SqlConnection(connectionString);
        await connection.OpenAsync();
        
        // Optional: Execute a simple query to verify the database is accessible
        using var command = new SqlCommand("SELECT 1", connection);
        var result = await command.ExecuteScalarAsync();
        
        return Results.Ok(new 
        {
            message = "Database connection successful",
            database = connection.Database,
            server = connection.DataSource,
            connectionState = connection.State.ToString()
        });
    }
    catch (SqlException sqlEx)
    {
        return Results.Problem(
            title: "Database Connection Error",
            detail: $"SQL Server error: {sqlEx.Message}",
            statusCode: StatusCodes.Status503ServiceUnavailable
        );
    }
    catch (Exception ex)
    {
        return Results.Problem(
            title: "Unexpected Error",
            detail: $"Error: {ex.Message}",
            statusCode: StatusCodes.Status500InternalServerError
        );
    }
})
.WithName("check-database");
```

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

# React
## Forms: 
 by using this practice, we will have a form container, each input will trigger only when its value, placeholder, visibility and ... will changes, regardless other changes in the form
```tsx
      <GreenFormContainer
        formInfo={formInfo as FormInfoProps}
        formInputs={formInputs}
        renderField={(item) => {
          const field = formData?.[item.id] ?? DEFAULT_DATA;

          return (
            <FormComponentConnector
              key={item.id}
              item={item}
              value={field.value}
              visible={true}
              placeholder={field.placeholder}
              required={field.required}
              onChange={onChange}
            />
          );
        }}
      />
```

```tsx 
interface Props {
  titlePosition?: caption_position;
  formInfo: FormInfoProps;
  formInputs: ComponentProps[];
  renderField: (item: FormComponentRenderProps) => React.ReactNode;
}

const GreenFormContainer: FC<Props> = ({
  titlePosition = caption_position.TOP,
  formInfo,
  formInputs,
  renderField,
}) => {
  const { structure, gridTemplateColumns } = useMemo(() => {
    const generator = formGridSystem(
      formInfo?.columnCount as number,
      formInputs
    );

    return {
      structure: generator.generateFormStructure(),
      gridTemplateColumns: generator.generateGridTemplateColumns(),
    };
  }, []);

  return (
    <div className="form-container">
      <div className="form-landing">
        <div className="form-inputs-container">
          <div
            className="grid-container component__scale--descktop1 "
            style={{
              display: "grid",
              gridTemplateColumns: gridTemplateColumns,
              rowGap: "5px",
              columnGap: "5px",
            }}
          >
            {structure.map((item: FormComponentRenderProps, index) => {
              return (
                <InputsCaptionWrapper
                  hasCaption={
                    ![componentTypeEnum.checkBox].includes(item.typeId)
                  }
                  key={`${index}-input`}
                  titlePosition={titlePosition}
                  caption={item.caption}
                  colSpan={item.colSpan}
                >
                  {renderField(item)}
                </InputsCaptionWrapper>
              );
            })}
          </div>
        </div>
      </div>
    </div>
  );
};

```

```tsx

export const DEFAULT_DATA = {
  value: null,
  placeholder: null,
  required: false,
  visible: true,
  inputName: null,
};

interface FormComponentConnectorProps extends ComponentDataProps {
  item: FormComponentRenderProps;
  onChange: (id: number, value: any, placeholder: string | null) => void;
}

export const FormComponentConnector = React.memo(
  function FormComponentConnector({
    item,
    placeholder,
    required,
    value,
    visible,
    onChange,
  }: FormComponentConnectorProps) {
    const langId = "FA";

    return (
      <ConfigProvider
        locale={langId === "FA" ? { ...faIR } : { ...enUS }}
        direction={langId === "FA" ? "rtl" : "ltr"}
      >
        <FormComponentSelector
          id={item.id as number}
          type={item.typeId}
          caption={item.caption}
          inputName={item.inputName}
          value={value}
          placeholder={placeholder as string}
          required={required}
          onChangeHandler={onChange}
        />
      </ConfigProvider>
    );
  },
  (prev, next) => {
    return (
      prev.item.id === next.item.id &&
      prev.item.typeId === next.item.typeId &&
      prev.onChange === next.onChange &&
      prev.value === next.value &&
      prev.placeholder === next.placeholder &&
      prev.required === next.required
    );
  }
);


```