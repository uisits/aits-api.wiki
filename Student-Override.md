# GET Request
```php
use Uisits\AitsApi\Request\AitsStudentOverride;

AitsStudentOverride::get(uin:'xxxxxxxxx', term: 'xxxxxx')

```

# Response
```php
Uisits\AitsApi\Response\StudentOverride\StudentOverride {#549 ▼ // routes/web.php:21
  #_additional: []
  #_dataContext: null
  +queryUIN: "650547906"
  +queryTermCode: "420248"
  +person: 
Uisits\AitsApi\Response
\
Person {#481 ▼
    #_additional: []
    #_dataContext: null
    +guid: "11202993"
    +pidm: "4916030"
    +uin: "650547906"
    +lastName: null
    +firstName: null
  }
  +overrides: 
Uisits\AitsApi\Response\StudentOverride
\
OverrideCollection {#534 ▼
    #items: array:2 [▼
      0 => 
Uisits\AitsApi\Response\StudentOverride
\
Override {#681 ▼
        #_additional: []
        #_dataContext: null
        +guid: "4822328"
        +pidm: "4916030"
        +termCode: "420248"
        +rule: 
Uisits\AitsApi\Response\StudentOverride
\
OverrideRule {#637 ▼
          #_additional: []
          #_dataContext: null
          +code: "CLOSED"
          +description: "Closed Section Override"
        }
        +subject: 
Uisits\AitsApi\Response
\
Subject {#684 ▼
          #_additional: []
          #_dataContext: null
          +code: "ACC"
          +description: "Accountancy"
        }
        +courseNum: "321"
        +sequenceNum: "A"
        +crn: "10015"
        +user: "NHAPA2"
        +activityDate: "2024-08-13"
      }
      1 => 
Uisits\AitsApi\Response\StudentOverride
\
Override {#551 ▼
        #_additional: []
        #_dataContext: null
        +guid: "4809455"
        +pidm: "4916030"
        +termCode: "420248"
        +rule: 
Uisits\AitsApi\Response\StudentOverride
\
OverrideRule {#671 ▼
          #_additional: []
          #_dataContext: null
          +code: "CLOSED"
          +description: "Closed Section Override"
        }
        +subject: 
Uisits\AitsApi\Response
\
Subject {#639 ▼
          #_additional: []
          #_dataContext: null
          +code: "ECO"
          +description: "Economics"
        }
        +courseNum: "213"
        +sequenceNum: "A"
        +crn: "12470"
        +user: "NHAPA2"
        +activityDate: "2024-07-31"
      }
    ]
    #escapeWhenCastingToString: false
  }
}
```

# PUT Request
```php
use Uisits\AitsApi\Request\AitsStudentOverride;

AitsStudentHold::put(term: 'xxxxxx', pidm:'4916030', crn: 'xxxxx', overrideCode: '4T', overrideDescription: 'Override'); // returns true for successful update or false
```

# DELETE Request
```php
use Uisits\AitsApi\Request\AitsStudentOverride;

AitsStudentHold::delete(term: 'xxxxxx', pidm:'4916030', crn: 'xxxxx', overrideCode: '4T', overrideDescription: 'Override'); // returns true for successful delete or false
```