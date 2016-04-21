Project Times are times that you want to assign to your timesheet.  You will pick a person, a project, a role, the number of minutes, and the day that you are assigning.  This will commonly be an aggregate of when you run timers (Clocked Times), but it can be manually edited to be any number of minutes that you choose.

## Project Time Index
- Route: /project_times
- Method: GET
- Expected Response:
```

```

## Project Time Create
- Route: /project_times
- Method: POST
- Required Fields:
    * start_date (format: 2016/04/23)
    * event_name
- Allowed Fields: 
    * end_date  (defaults to same day as start_date, format: 2016/04/23)
    * person_id (if blank, you will create a company wide holiday.)
    * hours (if blank, you will create a time block for the entire day.  Otherwise, enter a comma separated list for each day i.e. if you are taking two days of vacation with 4 hours the first day and 8 hours the next day, enter 4,8)
- Expected Response:
```

```

## Project Time Show
- Route: /project_times/id
- Method: GET
- Expected Response:
```

```

## Project Time Update
- Route: /project_times/id
- Method: PATCH
- Allowed Fields:
    * start_date (format: 2016/04/23)
    * event_name
    * end_date  (defaults to same day as start_date, format: 2016/04/23)
    * person_id (if blank, you will create a company wide holiday.)
    * hours (if blank, you will create a time block for the entire day.  Otherwise, enter a comma separated list for each day i.e. if you are taking two days of vacation with 4 hours the first day and 8 hours the next day, enter 4,8)
- Expected Response:
```

```

## Project Time Destroy
- Route: /project_times/id
- Method: DELETE
- Expected Response:
```

```