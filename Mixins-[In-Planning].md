


### Example 1A

    // mixins/src/greeter.lsn
    mixin Greeter {        
        // Function
        fn Greet(name : string) {
            Say "Hello " + name "!";
        }
    }
    
    // src/MyScript.lsn
    import "greeter"
    Host interface ICharacter {
        event TalkedTo(talker : string);
    }
    
    Script Class MyScript < ICharacter {
        include Greeter {
            out {
                Greet = Talk;
            }
        }
        
        on TalkedTo(talker: string) {
            Talk(talker);
        }
    }




### Example 1B

    // mixins/src/greeter.lsn
    mixin Greeter {
        MyName : string; // field
        
        // Function 
        fn Greet(subject : string) {
            Say "Hello " + subject "!" as MyName;
        }
    }
    
    // src/MyScript.lsn
    import "greeter"
    Host interface ICharacter {
        event TalkedTo(talker : string);
    }
    
    Script Class MyScript < ICharacter {
        include Greeter {
            in {
                MyName = Name;
            out {
                Greet = Talk;
            }
        }
        mut Name : string; // Field
        
        on TalkedTo(talker: string) {
            Talk(talker);
        }
    }




