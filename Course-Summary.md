# Request
```php
use Uisits\AitsApi\Request\AitsCourseSummary;

AitsCourseSummary::get(term: '420248');
```

# Response
```php
Illuminate\Support\Collection {#309 ▼ // routes/web.php:57
  #items: array:2 [▼
    0 => 
Uisits\AitsApi\Response\CourseSummary
\
CourseSummary {#504 ▼
      #_additional: []
      #_dataContext: null
      +term: "420248"
      +crn: "10002"
      +subject: 
Uisits\AitsApi\Response
\
Subject {#505 ▼
        #_additional: []
        #_dataContext: null
        +code: "ECO"
        +description: "Economics"
      }
      +number: "201"
    }
    1 => 
Uisits\AitsApi\Response\CourseSummary
\
CourseSummary {#507 ▼
      #_additional: []
      #_dataContext: null
      +term: "420248"
      +crn: "10005"
      +subject: 
Uisits\AitsApi\Response
\
Subject {#423 ▼
        #_additional: []
        #_dataContext: null
        +code: "ACC"
        +description: "Accountancy"
      }
      +number: "311"
    }
  ]
  #escapeWhenCastingToString: false
}
```
