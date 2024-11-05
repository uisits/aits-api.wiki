# Request

```php
AitsAzureRaceEthnicity::get(uin:'xxxxxxxxx');
```

# Response
```php
Uisits\AitsApi\Response\RaceEthnicity\RaceEthnicity {#719 ▼ // routes/web.php:70
  #_additional: []
  #_dataContext: null
  +pidm: "3690627"
  +uin: "676349803"
  +oldEthnicity: "6"
  +validEthnicity: 
Uisits\AitsApi\Response\RaceEthnicity
\
ValidEthnicity {#523 ▼
    #_additional: []
    #_dataContext: null
    +code: "1"
    +description: "Not Hispanic or Latino"
  }
  +race: 
Uisits\AitsApi\Response\RaceEthnicity
\
RaceCollection {#553 ▼
    #items: array:1 [▼
      0 => 
Uisits\AitsApi\Response\RaceEthnicity
\
Race {#670 ▼
        #_additional: []
        #_dataContext: null
        +validRace: 
Uisits\AitsApi\Response\RaceEthnicity
\
ValidRace {#636 ▼
          #_additional: []
          #_dataContext: null
          +code: "2"
          +description: "Asian"
        }
        +userId: "AKERS4"
        +dataOrigin: "Banner"
        +activityDatetime: "Mar 1, 2016, 11:32:34 AM"
        +validRegulatoryRace: 
Uisits\AitsApi\Response\RaceEthnicity
\
ValidRegulatoryRace {#683 ▼
          #_additional: []
          #_dataContext: null
          +code: "2"
          +description: "Asian"
        }
      }
    ]
    #escapeWhenCastingToString: false
  }
  +raceEthnicityConfirmation: 
Uisits\AitsApi\Response\RaceEthnicity
\
RaceEthnicityConfirmation {#722 ▼
    #_additional: []
    #_dataContext: null
    +confirmedIndicator: "Y"
    +confirmedDate: "Mar 1, 2016, 12:00:00 AM"
  }
}
```