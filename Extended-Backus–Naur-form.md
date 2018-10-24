LSN uses the "standard" definitions used by many programming languages for: identifiers, string literals, integer literals (support for hexadecimal and binary is not yet implemented), decimal/floating point literals (support for scientific notation is not yet implemented), and whitespace. Comments are C-style. It is insensitive to whitespace...

    type = identifier | "bool" | "double" | "int" | "string" |
        ("List" | "Vector"), "<", type, ">";
    code file = {file member};
    file member = using statement | function | type definition;
    using statement = (*current*) "#using", string literal ||
                      (*planned*) "using", string literal, ";";
    type definition = struct/record definition | host interface definition | script class definition;
    struct/record definition = ("struct" | "record"), "{", parameters, "}";
    parameters = identifier, ":", type, {identifier, ":", type};
    function = function head, body;
    function head = "fn", identifier, "(", [parameters], ")", ["->", (type | "()")];
    body = "{", {component}, "}";
    
    host interface definition = ("host", "interface" | "hostinterface"), identifier, "{",
        {host interface member},
    "}";
    host interface member = interface function | event;
    event = "event", identifier, "(", [parameters], ")", ";";
    interface function = function head, ";";
    
    script class definition = ["unique"], ("script", "class" | "script class"), identifier, ["<", identifier], "{",
        {script class member},
    "}";
    script class member = property | field | constructor | script class method |
        event listener | state;
    property = "property", identifier, ":", type, ";";
    field = "mut", identifier, ":", type, ";";
    constructor = "new", "(", [parameters], ")", body;
    script class method = "abstract", function head, ";" | ["virtual"] function
    event listener = "on", identifier, "(",[parameters],")", body;
    state = ("auto"), "state", identifier, "{",
        {state member},
    "}";
    state member = function | event listener (*ToDo: add start block, which runs when entering the state...*);
    
    
    body = {component};
    component = statement | control structure;
    statement = assignment | reassignment | ...;
    
    
    control structure = if control | for control | while control | choice control | ...;
    
    
    choice control = "choice", "{", choice block, {choice block}, "}";
    choice block = [expression, ":" (*the condition, not yet implemented*)],
        expression (*the text to display*), "{", body, "}"
    
    
    
    
    
    expression = literal | function call | binary expression | unary expression |
        identifier (*a variable or an in-scope field or property*) | ...
    
    
    