


### Example 1

    // mixins/src/greeter.lsn
    mixin Greeter {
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




