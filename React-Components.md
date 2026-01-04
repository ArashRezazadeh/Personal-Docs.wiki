# Calendar: 
```tsx
const CalendarAsReport: FC<Props> = ({ height, fromDate, toDate }) => {
  // NOTE: we can change the "calendarModule" function to create days base on our logic
  // for now this module will create days and weeks base on the
  const { calendarColumns, weeks } = useMemo(() => {
    const m = calendarModule(calendarType.SHAMSI, "dddd");

    const fDate = moment(fromDate);
    const tDate = moment(toDate);
    m.initiate(fDate, tDate);

    return {
      calendarColumns: m.daysOfWeek,
      weeks: m.weeks,
    };
  }, []);

  return <Table columns={calendarColumns} rows={weeks} height={height} />;


interface TableColumnsProps extends WeekDays {}
interface TableRowsProps extends MonthDay {}

interface TableProps {
  columns: TableColumnsProps[];
  rows: TableRowsProps[][];
  height: number;
}

const Table: FC<TableProps> = ({ columns, rows, height }) => {
  return (
    <div className="flex flex-col h-full border rounded">
      <div style={{ height: `${height}px` }} className="overflow-auto">
        <table className="w-full table-fixed">
          <thead className="sticky top-0 bg-white z-10">
            <tr>
              {columns.map((col, index) => (
                <th
                  className="calendar__th px-4 py-2 border-b"
                  style={{
                    textAlign: "center",
                    width: `${100 / columns.length}%`,
                  }}
                  key={`cal-col-${index}`}
                >
                  {col.title}
                </th>
              ))}
            </tr>
          </thead>
          <tbody>
            {rows.map((row, rid) => (
              <tr
                key={`row-id-${rid}`}
                className="relative text-center h-[130px] hover:bg-gray-50"
              >
                {row.map((day, dayIndex) => (
                  <td
                    key={`day-${dayIndex}`}
                    className="relative px-4 py-2 border"
                    style={{
                      textAlign: "center",
                      width: `${100 / columns.length}%`,
                    }}
                  >
                    {day.date.toString()}
                  </td>
                ))}
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  );
};
};

const calendarModule = (
  calType: calendarType,
  headerFormat?: "dddd" | "dd"
): {
  initiate: (fromDate: moment.Moment, toDate: moment.Moment) => void;
  daysOfWeek: WeekDays[];
  weeks: MonthDay[][]; // Changed from MonthDay[] to MonthDay[][]
} => {
  const daysOfWeek: WeekDays[] = [];
  const weeks: MonthDay[][] = [];

  const initiate = (fromDate: moment.Moment, toDate: moment.Moment) => {
    // Clear previous data
    daysOfWeek.length = 0;
    weeks.length = 0;

    // Generate week days header
    generateDays(fromDate);

    // Generate weeks between dates
    generateWeeksBetweenDates(fromDate, toDate);
  };

  const generateDays = (referenceDate: moment.Moment) => {
    // Get the start of the week for the reference date
    const startOfWeek = referenceDate.clone().startOf("week");

    for (let i = 0; i < 7; i++) {
      daysOfWeek.push({
        title: startOfWeek
          .clone()
          .add(i, "days")
          .format(headerFormat ?? "dd"),
      } as WeekDays);
    }
  };

  const generateWeeksBetweenDates = (
    fromDate: moment.Moment,
    toDate: moment.Moment
  ) => {
    // Start from the beginning of the week containing fromDate
    let currentWeekStart = fromDate.clone().startOf("week");
    const endDate = toDate.clone().endOf("week");

    // Generate weeks until we reach the end date
    while (currentWeekStart.isSameOrBefore(endDate, "day")) {
      const weekDays: MonthDay[] = [];

      // Generate 7 days for this week
      for (let i = 0; i < 7; i++) {
        const currentDate = currentWeekStart.clone().add(i, "days");

        // Check if the date is within the fromDate-toDate range
        // const isInRange =
        //   currentDate.isSameOrAfter(fromDate, "day") &&
        //   currentDate.isSameOrBefore(toDate, "day");

        // Determine if this date should use jalaali or gregorian calendar
        const dateObj = currentDate;
        calType === calendarType.SHAMSI
          ? jMoment(currentDate.toDate())
          : moment(currentDate);

        weekDays.push({
          date: dateObj,
          //   isThisMonth: false, // You might want to adjust this based on your needs
          //   isInRange: isInRange,
        } as MonthDay);
      }

      weeks.push(weekDays);

      // Move to the next week
      currentWeekStart = currentWeekStart.add(7, "days");
    }
  };

  return { initiate, daysOfWeek, weeks };
};

```
