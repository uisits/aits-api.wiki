# Request

```php
use Uisits\AitsApi\Request\AzureRequest\AitsAzureBasicEmployee;

AitsAzureBasicEmployee::get(uin:'xxxxxxxxx')
```

# Response

```php
Uisits\AitsApi\Response\AzureBasicEmployee\AzureEmployee {#1009 ▼ // routes/web.php:75
  #_additional: []
  #_dataContext: null
  +status: "A"
  +workPeriod: ""
  +userid: "MGLADNEY"
  +timeStatus: "O"
  +group: "C"
  +sourceApplication: "IntlTaxNav"
  +flsa: "N"
  +institutionalId: "xxxxxxxxx"
  +validCampus: 
Uisits\AitsApi\Response\Campus
 {#725 ▼
    #_additional: []
    #_dataContext: null
    +code: "S"
    +description: "UIS Springfield"
  }
  +homeOrganization: 
Uisits\AitsApi\Response\AzureBasicEmployee\HomeOrganization
 {#487 ▼
    #_additional: []
    #_dataContext: null
    +validChartOfAccounts: 
Uisits\AitsApi\Response\AzureBasicEmployee\KeyValue
 {#802 ▼
      #_additional: []
      #_dataContext: null
      +code: "4"
      +description: "University of Illinois -Springfield"
    }
    +validOrganization: Uisits\AitsApi\Response\AzureBasicEmployee\KeyValue
 {#814 ▼
      #_additional: []
      #_dataContext: null
      +code: "305000"
      +description: "XXXXXXXXXX"
    }
  }
  +distributionOrganization: Uisits\AitsApi\Response\AzureBasicEmployee\DistributionOrganization
 {#837 ▼
    #_additional: []
    #_dataContext: null
    +validChartOfAccounts: Uisits\AitsApi\Response\AzureBasicEmployee\KeyValue
 {#848 ▼
      #_additional: []
      #_dataContext: null
      +code: "4"
      +description: "University of Illinois -Springfield"
    }
    +validOrganization: Uisits\AitsApi\Response\AzureBasicEmployee\KeyValue
 {#847 ▼
      #_additional: []
      #_dataContext: null
      +code: "305000"
      +description: "Information Technology Svcs"
    }
  }
  +validEmployeeClass: Uisits\AitsApi\Response\AzureBasicEmployee\KeyValue
 {#852 ▼
    #_additional: []
    #_dataContext: null
    +code: "CC"
    +description: "CS 75Hr/pay ExA Ben Elig"
  }
  +validLeaveCategory: Uisits\AitsApi\Response\AzureBasicEmployee\KeyValue
 {#762 ▼
    #_additional: []
    #_dataContext: null
    +code: "11"
    +description: "CS 37.5 Ex 2 FH"
  }
  +validBenefitCategory: Uisits\AitsApi\Response\AzureBasicEmployee\KeyValue
 {#737 ▼
    #_additional: []
    #_dataContext: null
    +code: "B1"
    +description: "FT Bi-Weekly All Benefits"
  }
  +employmentDates: Uisits\AitsApi\Response\AzureBasicEmployee\EmploymentDates
 {#885 ▼
    #_additional: []
    #_dataContext: null
    +firstHireDate: Carbon\Carbon @1484784000
 {#889 ▶}
    +currentHireDate: Carbon\Carbon @1528070400
 {#890 ▶}
    +adjustedServiceDate: Carbon\Carbon @1528070400
 {#893 ▶}
    +seniorityDate: Carbon\Carbon @1528070400
 {#775 ▶}
    +firstWorkDate: Carbon\Carbon @1484784000
 {#494 ▶}
  }
  +employmentLeave: Uisits\AitsApi\Response\AzureBasicEmployee\EmploymentLeave
 {#962 ▼
    #_additional: []
    #_dataContext: null
    +reason: ""
  }
  +employmentTermination: Uisits\AitsApi\Response\AzureBasicEmployee\EmploymentTermination
 {#996 ▼
    #_additional: []
    #_dataContext: null
  }
  +eVerifyCaseNumber: null
  +eVerifyEffectiveDate: null
  +homeCollege: Uisits\AitsApi\Response\AzureBasicEmployee\KeyValue
 {#1006 ▼
    #_additional: []
    #_dataContext: null
    +code: "SB"
    +description: "Provost & VC Acad Affairs"
  }
}
```