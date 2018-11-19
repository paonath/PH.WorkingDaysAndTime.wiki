# Calculated HoliDay
A holiday calculated runtime, giving year param.

The code above explain how to create a calculated-holiday for U.S. ThanksgivingDay (the fourth Thursday of November)

**ThanksgivingDay**
```c#
    /// <summary>
    /// U.S. Thanksgiving Day
    ///
    /// the fourth Thursday of November
    /// </summary>
    public class ThanksgivingDay : CalculatedHoliDay
    {
        public ThanksgivingDay()
        : base(0, 0)
           
        {
        }
        public override DateTime Calculate(int year)
        {
            var lastNovember = new DateTime(year,11,30);
            var pThursday    = lastNovember.AddDays(-7);

            if (pThursday.DayOfWeek == DayOfWeek.Thursday)
            {
                return pThursday;
            }
            else
            {
                var diff = ((int)pThursday.DayOfWeek -(int)DayOfWeek.Thursday);
		
                var fThursday = pThursday.AddDays( -(diff) );
                return fThursday;
            }
        }

        public override Type GetHolyDayType()
        {
            return typeof(ThanksgivingDay);
        }
    }

```
