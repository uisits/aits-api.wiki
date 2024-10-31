# Request
```php
use Uisits\AitsApi\Request\AitsStudentRoster;

AitsStudentRoster::get(term: 'xxxxxx', crn:'xxxxx')

```

# Response
```php
Uisits\AitsApi\Response\StudentRoster
\
StudentRoster {#696 ▼
      #_additional: []
      #_dataContext: null
      +lightweightPerson: 
Uisits\AitsApi\Response
\
LightWeightPerson {#428 ▼
        #_additional: []
        #_dataContext: null
        +name: array:2 [▼
          "lastName" => "Coryell"
          "firstName" => "Carter"
        ]
        +institutionalId: "657913980"
      }
      +email: 
Uisits\AitsApi\Response\StudentRoster
\
StudentRosterEmailCollection {#558 ▼
        #items: array:3 [▼
          0 => 
Uisits\AitsApi\Response\StudentRoster
\
StudentRosterEmail {#562 ▼
            #_additional: []
            #_dataContext: null
            +displayOnWeb: "N"
            +status: "A"
            +type: "2TST"
            +preferred: "N"
            +emailAddress: "CARTERCORYELL1@GMAIL.COM.xxxyyyzzz"
          }
          1 => 
Uisits\AitsApi\Response\StudentRoster
\
StudentRosterEmail {#416 ▼
            #_additional: []
            #_dataContext: null
            +displayOnWeb: "Y"
            +status: "A"
            +type: "PERS"
            +preferred: "N"
            +emailAddress: "cartercoryell1@gmail.com.xxxyyyzzz"
          }
          2 => 
Uisits\AitsApi\Response\StudentRoster
\
StudentRosterEmail {#415 ▼
            #_additional: []
            #_dataContext: null
            +displayOnWeb: "Y"
            +status: "A"
            +type: "UI"
            +preferred: "Y"
            +emailAddress: "ccory2@uis.edu.xxxyyyzzz"
          }
        ]
        #escapeWhenCastingToString: false
      }
      +courseReferenceNumber: "14547"
      +validTerm: 
Uisits\AitsApi\Response\StudentRoster
\
ValidTerm {#619 ▼
        #_additional: []
        #_dataContext: null
        +code: "420248"
        +description: "Fall 2024 - Springfield"
      }
      +validRegistrationStatus: 
Uisits\AitsApi\Response\StudentRoster
\
ValidRegistrationStatus {#670 ▼
        #_additional: []
        #_dataContext: null
        +code: "RW"
        +description: "**Web Registered**"
      }
      +validCourseRegistrationLevel: 
Uisits\AitsApi\Response\StudentRoster
\
ValidCourseRegistrationLevel {#709 ▼
        #_additional: []
        #_dataContext: null
        +code: "4U"
        +description: "Undergrad - Springfield"
      }
    }
```