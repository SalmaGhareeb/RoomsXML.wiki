### Authority 
The authority information, required by all Web Service operations, combines authentication and configuration:
   
       `$auth = new RoomsXMLAuthentication();

        $auth->setOrg(**); //Agency ID
        $auth->setUserName(***); //Username 
        $auth->setPassword(***); //Password
        $auth->setVersion('1.26');
        $auth->setCurrency('USD'); 
        $auth->setLanguage('en');//optional
        $auth->setDebugMode(true);//optional
        $auth->setTestMode(true);//optional
        $availability = new AvailabilitySearch($auth);`