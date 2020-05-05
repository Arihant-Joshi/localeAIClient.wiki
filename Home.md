# Instructions
* Make sure the dependencies are met on your system
  1. The version of Python is given in [runtime.txt](https://github.com/Arihant-Joshi/localeAIClient/blob/master/runtime.txt).
  2. The dependencies are given in [requirements.txt](https://github.com/Arihant-Joshi/localeAIClient/blob/master/requirements.txt). This can be done using the pip command as-
```bash
pip install requirements.txt
```
* Running the Code
  1. Run cli.py file
       ```bash
       python3 cli.py
       ```
  2. Give **Credentials** to the Database. By default, these credentials can be used-  
      ```
      username: djAdmin  
      password: locale.ai  
      ```
     This starts the CLI, which can be used to access the django API.  
  3. The **CLI** supports the following **commands**,-  
      * GET - Gets data from the database.  
         Options-  
         -p - Path to the output file. REQUIRED.  
         -c - Output is stored as csv if flag is given, else as json. OPTIONAL.  
         -b - Booking_id, in case only one entry is to be fetched. OPTIONAL.  
      * POST - Posts data to the database.  
         Options-  
         -p - Path to the input file. REQUIRED.  
         -c - Input is processed as csv if flag is given, else as json. OPTIONAL.
      * PUT - PUTS data from the database.  
         Options-  
         -p - Path to the input file. REQUIRED.  
         -c - Input is processed as csv if flag is given, else as json. OPTIONAL.  
      * DELETE - deletes data from the database.  
         Options-    
         -b - Booking_id, of the entry to be deleted. REQUIRED.  
  4. **Input Data Format**  
      * CSV - The First Row Contains the Columns, and subsequent rows contain values, separated by comma.  
        Example
        ```
        id,booking_id,user_id,vehicle_model_id,package_id,travel_type_id,from_area_id,to_area_id,from_city_id,to_city_id,from_date,to_date,online_booking,mobile_site_booking,booking_created,from_lat,from_long,to_lat,to_from_long,Car_Cancellation
        14,992,992222,1234,,1,,,,,2020-05-04T16:27:06Z,2020-05-04T16:27:12Z,1,1,2020-05-04T16:27:20Z,,,,,0
        ```
      * JSON Array - In case of multiple Post/Put entries, use have one outer JSON Array surrounded by [], with each element being a JSON dictionary, and representing a row.  
        ```
        [{
            "id": 13,
            "booking_id": 991,
            "user_id": 991111,
            "vehicle_model_id": 1234,
            "package_id": null,
            "travel_type_id": 1,
            "from_area_id": null,
            "to_area_id": null,
            "from_city_id": null,
            "to_city_id": null,
            "from_date": "2020-05-04T16:27:06Z",
            "to_date": "2020-05-04T16:27:12Z",
            "online_booking": 1,
            "mobile_site_booking": 1,
            "booking_created": "2020-05-04T16:27:20Z",
            "from_lat": null,
            "from_long": null,
            "to_lat": null,
            "to_from_long": null,
            "Car_Cancellation": 0
        },
            "id": 14,
            "booking_id": 992,
            "user_id": 992222,
            "vehicle_model_id": 1234,
            "package_id": null,
            "travel_type_id": 1,
            "from_area_id": null,
            "to_area_id": null,
            "from_city_id": null,
            "to_city_id": null,
            "from_date": "2020-05-04T16:27:06Z",
            "to_date": "2020-05-04T16:27:12Z",
            "online_booking": 1,
            "mobile_site_booking": 1,
            "booking_created": "2020-05-04T16:27:20Z",
            "from_lat": null,
            "from_long": null,
            "to_lat": null,
            "to_from_long": null,
            "Car_Cancellation": 0
        }]
        
        ```
      *  JSON Dictionary - Useful for passing only one row.  
        ```
        {
            "id": 13,
            "booking_id": 991,
            "user_id": 991111,
            "vehicle_model_id": 1234,
            "package_id": null,
            "travel_type_id": 1,
            "from_area_id": null,
            "to_area_id": null,
            "from_city_id": null,
            "to_city_id": null,
            "from_date": "2020-05-04T16:27:06Z",
            "to_date": "2020-05-04T16:27:12Z",
            "online_booking": 1,
            "mobile_site_booking": 1,
            "booking_created": "2020-05-04T16:27:20Z",
            "from_lat": null,
            "from_long": null,
            "to_lat": null,
            "to_from_long": null,
            "Car_Cancellation": 0
        }
        ```
4. **HTTP Error**  
   In case of HTTP errors in the operations, the HTTP status code is printed, and the CLI asks for the next command.