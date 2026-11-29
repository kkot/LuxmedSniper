# LuxmedSniper
LUX MED appointments sniper
=======================================
Simple tool to notify about available slot in LUX MED medical care service using pushover notifications.

How to use LuxmedSniper?
--------------------
First of all create virtualenv and install Python requirements from requirements.txt

1) For each luxmed users create configuration file (yaml format) and save it for example as luxmed_username.yml:
```
luxmed:
  email: EMAIL
  password: PASSWORD
luxmedsniper:
  doctor_locators:
    - id: 1*7409*-1*-1 # (cityId, serviceVariantId, facilitiesIds, doctorsIds) -1 means any.
      # You can get those ids by calling script with "--dump-ids" argument: python3 luxmed_sniper.py --dump-ids
      name: Your unique search name
      enabled: False  # temporary disable from searching
      preferred_hours: [8, 16]  # Optional: specify preferred hours range (inclusive) in 24h format
      exclude_keywords: ["Mokotów", "Stażysta"]  # Optional: exclude appointments where clinic or doctor name contains any of these keywords
    - id: 1*7681*-1*-1
      name: Your unique search name 2
      enabled: True
      preferred_hours: [9, 14]  # This will look for appointments between 9:00 and 14:59
  lookup_time_days: 14 # How many days from now should script look at.
pushover:
  user_key: # Your pushover.net user key
  api_token:  # pushover.net App API Token
  message_template: "New visit! {AppointmentDate} at {ClinicPublicName} - {DoctorName}"
  title: "New Lux Med visit available!" # Pushover message topic
misc:
  notifydb: ./notifications-{email}.db # State file used to remember which notifications has been sent already
```

With pushover enabled you also get one alert when runs start failing (e.g. login errors) and one when they recover.

You also get a quiet daily summary (first run after `daily_summary_hour`, default 8, Warsaw time) showing how many runs and
failures there were and, for each doctor locator, how many slots the last check saw, how many matched your filters, and the earliest one.
If it stops arriving, the sniper isn't running. Set `daily_summary_hour: null` to turn it off.

2) Run it
```
nohup python3 luxmed_sniper.py -c /path/to/luxmed_john.yml &
```
or you can split the configuration into separate users/doctors/providers config files
```
nohup python3 luxmed_sniper.py -c user_config.yml luxmed_john.yml &
```

You can also run the script once and exit (without continuous checking):
```
python3 luxmed_sniper.py --once -c /path/to/luxmed_john.yml
```

3) Wait for new appointment notifications in your pushover app on mobile :)!

Configuration Options
--------------------
- `preferred_hours`: Optional list of two integers specifying the preferred time range for appointments in 24-hour format. For example, `[8, 16]` will only show appointments between 8:00 and 16:59. The range is inclusive.
- `exclude_keywords`: Optional list of strings to exclude appointments based on clinic or doctor name. If any keyword matches either the clinic name or doctor name (case-insensitive), the appointment will be excluded.

Command Line Options
--------------------
- `-c, --config`: Configuration file path(s). You can specify multiple configuration files.
- `-d, --delay`: Delay in seconds between fetching updates (default: 30).
- `--once`: Run the script only once and exit (without continuous checking).
- `--dump-ids`: Dump current IDs for cities, services, facilities, and doctors.
- `--dump-ids-city`: Dump facilities and doctors only from a specific city (wildcard pattern).
- `--dump-ids-doctors`: Dump facilities and doctors information (requires many requests).

# Warning

Please be advised that running too many queries against LuxMed API may result in locking your LuxMed account.
Breaching the 'fair use policy' for the first time locks the account temporarily for 1 day.
Breaching it again locks it indefinitely and manual intervention with "Patient Portal Support" is required to unlock it.
