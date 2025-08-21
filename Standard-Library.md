## Overview

O²L provides a comprehensive standard library with over 200 built-in methods across multiple modules. The standard library follows O²L's object-oriented principles, treating all functionality as methods on objects.

## Core System Libraries

### System Module

The `System` object provides fundamental system operations:

```o2l
Object SystemExample {
    @external method useSystem(): Void {
        # Output operations
        System.print("Hello ")
        System.println("World!")
        System.printf("Number: %d, Text: %s\n", 42, "test")
        
        # Input operations  
        userInput: Text = System.readLine("Enter your name: ")
        System.println("Hello, %s!", userInput)
        
        # Environment and system info
        currentTime: Long = System.currentTimeMillis()
        nanoTime: Long = System.nanoTime()
        
        # Program control
        System.exit(0)  # Exit with status code
        
        # Memory management
        System.gc()  # Suggest garbage collection
        
        # System properties
        osName: Text = System.getProperty("os.name")
        javaVersion: Text = System.getProperty("java.version")
    }
}
```

### System.IO Module

File and I/O operations:

```o2l
import system.io

Object IOExample {
    @external method useIO(): Void {
        # File reading
        content: Text = io.readFile("example.txt")
        lines: List<Text> = io.readLines("data.txt")
        
        # File writing
        io.writeFile("output.txt", "Hello World")
        io.appendFile("log.txt", "New log entry\n")
        
        # File operations
        exists: Bool = io.fileExists("test.txt")
        size: Long = io.fileSize("data.dat")
        deleted: Bool = io.deleteFile("temp.txt")
        
        # Directory operations
        created: Bool = io.createDirectory("new_folder")
        files: List<Text> = io.listFiles("./")
        isDir: Bool = io.isDirectory("folder")
        
        # Path operations
        fullPath: Text = io.getAbsolutePath("../file.txt")
        filename: Text = io.getFileName("/path/to/file.txt")  # "file.txt"
        extension: Text = io.getFileExtension("document.pdf")  # "pdf"
    }
}
```

### System.FS (Filesystem) Module

Advanced filesystem operations:

```o2l
import system.fs

Object FilesystemExample {
    @external method useFilesystem(): Void {
        # Path construction and manipulation
        path: Path = fs.path("home", "user", "documents", "file.txt")
        parentPath: Path = path.parent()
        filename: Text = path.filename()
        extension: Text = path.extension()
        
        # Path queries
        exists: Bool = path.exists()
        isFile: Bool = path.isFile()
        isDirectory: Bool = path.isDirectory()
        isSymlink: Bool = path.isSymbolicLink()
        
        # File metadata
        size: Long = path.size()
        lastModified: DateTime = path.lastModified()
        permissions: Permissions = path.permissions()
        
        # File operations
        path.copy(fs.path("backup", "file.txt"))
        path.move(fs.path("archive", "old_file.txt"))
        path.delete()
        
        # Directory operations
        dirPath: Path = fs.path("my_directory")
        dirPath.createDirectories()  # Create directory and parents
        
        # Directory traversal
        files: List<Path> = dirPath.listFiles()
        allFiles: List<Path> = dirPath.walkFiles()  # Recursive
        
        # Filtering files
        textFiles: List<Path> = dirPath.listFiles()
            .filter(p -> p.extension() == "txt")
        
        # Temporary files
        tempFile: Path = fs.createTempFile("prefix", ".tmp")
        tempDir: Path = fs.createTempDirectory("temp_dir")
        
        # Working directory
        currentDir: Path = fs.currentDirectory()
        fs.setCurrentDirectory(fs.path("new_directory"))
    }
}
```

## Mathematical Libraries

### Math Library

Comprehensive mathematical functions (40+ methods):

```o2l
import math

Object MathExample {
    @external method useMath(): Void {
        # Mathematical constants
        pi: Double = math.PI
        e: Double = math.E
        phi: Double = math.PHI  # Golden ratio
        
        # Basic functions
        absolute: Double = math.abs(-5.5)      # 5.5
        maximum: Double = math.max(10.0, 15.0) # 15.0
        minimum: Double = math.min(10.0, 15.0) # 10.0
        
        # Power and root functions
        power: Double = math.pow(2.0, 8.0)     # 256.0
        squareRoot: Double = math.sqrt(16.0)   # 4.0
        cubeRoot: Double = math.cbrt(27.0)     # 3.0
        nthRoot: Double = math.nroot(32.0, 5)  # 2.0 (5th root)
        
        # Exponential and logarithmic
        exp: Double = math.exp(1.0)            # e^1 ≈ 2.718
        naturalLog: Double = math.log(math.E)  # 1.0
        log10: Double = math.log10(100.0)      # 2.0
        log2: Double = math.log2(8.0)          # 3.0
        logBase: Double = math.logb(125.0, 5.0) # 3.0
        
        # Trigonometric functions (radians)
        sine: Double = math.sin(math.PI / 2)   # 1.0
        cosine: Double = math.cos(0.0)         # 1.0
        tangent: Double = math.tan(math.PI / 4) # 1.0
        
        # Inverse trigonometric
        arcsine: Double = math.asin(1.0)       # π/2
        arccosine: Double = math.acos(1.0)     # 0.0
        arctangent: Double = math.atan(1.0)    # π/4
        atan2: Double = math.atan2(1.0, 1.0)   # π/4
        
        # Hyperbolic functions
        sinh: Double = math.sinh(0.0)          # 0.0
        cosh: Double = math.cosh(0.0)          # 1.0
        tanh: Double = math.tanh(0.0)          # 0.0
        
        # Rounding functions
        ceiling: Double = math.ceil(4.3)       # 5.0
        floor: Double = math.floor(4.7)        # 4.0
        rounded: Double = math.round(4.6)      # 5.0
        truncated: Double = math.trunc(4.9)    # 4.0
        
        # Random numbers
        random: Double = math.random()         # 0.0 ≤ x < 1.0
        randomInt: Int = math.randomInt(1, 10) # 1 ≤ x ≤ 10
        
        # Statistical functions
        numbers: List<Double> = [1.0, 2.0, 3.0, 4.0, 5.0]
        mean: Double = math.mean(numbers)      # 3.0
        median: Double = math.median(numbers)  # 3.0
        mode: List<Double> = math.mode(numbers)
        stdDev: Double = math.standardDeviation(numbers)
        variance: Double = math.variance(numbers)
        
        # Degree/radian conversion
        radians: Double = math.toRadians(180.0) # π
        degrees: Double = math.toDegrees(math.PI) # 180.0
        
        # Special functions
        factorial: Long = math.factorial(5)     # 120
        gcd: Int = math.gcd(48, 18)            # 6
        lcm: Int = math.lcm(12, 15)            # 60
        
        # Validation
        isFinite: Bool = math.isFinite(5.0)    # true
        isInfinite: Bool = math.isInfinite(1.0 / 0.0) # true
        isNaN: Bool = math.isNaN(0.0 / 0.0)    # true
    }
}
```

## Date and Time Library

Comprehensive datetime functionality (65+ functions):

```o2l
import datetime

Object DateTimeExample {
    @external method useDateTime(): Void {
        # Current date and time
        now: DateTime = datetime.now()
        utcNow: DateTime = datetime.utcNow()
        today: Date = datetime.today()
        
        # Creating specific dates
        specificDate: Date = datetime.date(2024, 3, 15)
        specificTime: Time = datetime.time(14, 30, 45)
        specificDateTime: DateTime = datetime.dateTime(2024, 3, 15, 14, 30, 45)
        
        # Parsing from strings
        parsedDate: Date = datetime.parseDate("2024-03-15", "yyyy-MM-dd")
        parsedTime: Time = datetime.parseTime("14:30:45", "HH:mm:ss")
        parsedDateTime: DateTime = datetime.parseDateTime("2024-03-15T14:30:45", "yyyy-MM-ddTHH:mm:ss")
        
        # Formatting
        formatted: Text = now.format("yyyy-MM-dd HH:mm:ss")
        iso8601: Text = now.toISOString()
        customFormat: Text = now.format("EEEE, MMMM d, yyyy 'at' h:mm a")
        
        # Date arithmetic
        tomorrow: Date = today.plusDays(1)
        nextWeek: Date = today.plusWeeks(1)
        nextMonth: Date = today.plusMonths(1)
        nextYear: Date = today.plusYears(1)
        
        yesterday: Date = today.minusDays(1)
        lastHour: DateTime = now.minusHours(1)
        
        # Duration calculations
        duration: Duration = datetime.between(yesterday, today)
        days: Long = duration.toDays()
        hours: Long = duration.toHours()
        minutes: Long = duration.toMinutes()
        seconds: Long = duration.toSeconds()
        
        # Date components
        year: Int = now.year()
        month: Int = now.month()
        day: Int = now.day()
        hour: Int = now.hour()
        minute: Int = now.minute()
        second: Int = now.second()
        dayOfWeek: Int = now.dayOfWeek()
        dayOfYear: Int = now.dayOfYear()
        
        # Date queries
        isLeapYear: Bool = now.isLeapYear()
        isWeekend: Bool = now.isWeekend()
        isToday: Bool = specificDate.isToday()
        isBefore: Bool = yesterday.isBefore(today)
        isAfter: Bool = tomorrow.isAfter(today)
        
        # Timezone operations
        utc: DateTime = now.toUTC()
        local: DateTime = utcNow.toLocalTime()
        timezone: DateTime = now.toTimeZone("America/New_York")
        
        # Calendar operations
        startOfDay: DateTime = now.startOfDay()
        endOfDay: DateTime = now.endOfDay()
        startOfWeek: Date = today.startOfWeek()
        endOfMonth: Date = today.endOfMonth()
        
        # Timestamps
        unixTimestamp: Long = now.toUnixTimestamp()
        fromTimestamp: DateTime = datetime.fromUnixTimestamp(1679759445)
        
        # Relative formatting
        relative: Text = yesterday.toRelativeString()  # "1 day ago"
        humanDuration: Text = duration.toHumanString() # "1 day"
    }
}
```

## Text Processing Libraries

### Regular Expressions

Pattern matching and text manipulation (12 methods):

```o2l
import regexp

Object RegexpExample {
    @external method useRegexp(): Void {
        text: Text = "The year 2024 was great, but 2025 will be better!"
        
        # Pattern matching
        yearPattern: Regexp = regexp.compile("\\d{4}")
        emailPattern: Regexp = regexp.compile("[\\w._%+-]+@[\\w.-]+\\.[A-Za-z]{2,}")
        
        # Find matches
        hasMatch: Bool = yearPattern.test(text)        # true
        firstMatch: Text = yearPattern.find(text)      # "2024"
        allMatches: List<Text> = yearPattern.findAll(text) # ["2024", "2025"]
        
        # Match groups
        urlPattern: Regexp = regexp.compile("(https?)://([\\w.-]+)/(\\S*)")
        url: Text = "Visit https://example.com/path/page.html"
        match: Match = urlPattern.match(url)
        
        if (match.found()) {
            fullMatch: Text = match.group(0)     # Full URL
            protocol: Text = match.group(1)     # "https"
            domain: Text = match.group(2)       # "example.com"
            path: Text = match.group(3)         # "path/page.html"
            
            groups: List<Text> = match.groups() # All groups
        }
        
        # Replace operations
        censored: Text = yearPattern.replace(text, "XXXX")
        replacedAll: Text = yearPattern.replaceAll(text, "YEAR")
        replacedWithFunction: Text = yearPattern.replaceAll(text, 
            (match: Text) -> "Year " + match)
        
        # Split text
        parts: List<Text> = regexp.compile("[,.]").split("apple,banana.cherry")
        # Result: ["apple", "banana", "cherry"]
        
        # Validation patterns
        emailValid: Bool = regexp.isValidEmail("user@example.com")
        urlValid: Bool = regexp.isValidUrl("https://example.com")
        phoneValid: Bool = regexp.isValidPhone("+1-555-123-4567")
        
        # Common patterns (pre-compiled)
        digits: Regexp = regexp.DIGITS        # \\d+
        letters: Regexp = regexp.LETTERS      # [A-Za-z]+
        word: Regexp = regexp.WORD           # \\w+
        whitespace: Regexp = regexp.WHITESPACE # \\s+
    }
}
```

### URL Library

URL parsing, construction, and manipulation (26 methods):

```o2l
import url

Object URLExample {
    @external method useURL(): Void {
        # Parsing URLs
        webUrl: URL = url.parse("https://user:pass@example.com:8080/path/to/page?query=value&key=data#section")
        
        # URL components
        scheme: Text = webUrl.scheme()        # "https"
        username: Text = webUrl.username()    # "user"  
        password: Text = webUrl.password()    # "pass"
        host: Text = webUrl.host()           # "example.com"
        port: Int = webUrl.port()            # 8080
        path: Text = webUrl.path()           # "/path/to/page"
        query: Text = webUrl.query()         # "query=value&key=data"
        fragment: Text = webUrl.fragment()    # "section"
        
        # URL building
        builder: URLBuilder = url.builder()
        builtUrl: URL = builder
            .scheme("https")
            .host("api.example.com")
            .port(443)
            .path("/v1/users")
            .queryParam("limit", "10")
            .queryParam("offset", "0")
            .build()
        
        # Query parameters
        params: Map<Text, Text> = webUrl.queryParams()
        queryValue: Text = webUrl.getQueryParam("query")  # "value"
        hasParam: Bool = webUrl.hasQueryParam("key")      # true
        
        # URL manipulation
        withPath: URL = webUrl.withPath("/new/path")
        withQuery: URL = webUrl.withQuery("new=query")
        withFragment: URL = webUrl.withFragment("new-section")
        
        # Adding/removing query parameters
        withParam: URL = webUrl.addQueryParam("new", "param")
        withoutParam: URL = webUrl.removeQueryParam("key")
        
        # URL validation and normalization
        isValid: Bool = url.isValid("https://example.com")
        normalized: URL = webUrl.normalize()
        
        # URL encoding/decoding
        encoded: Text = url.encode("hello world!")      # "hello%20world%21"
        decoded: Text = url.decode("hello%20world%21")  # "hello world!"
        
        # Path operations
        pathSegments: List<Text> = webUrl.pathSegments() # ["path", "to", "page"]
        parentPath: Text = webUrl.parentPath()           # "/path/to"
        fileName: Text = webUrl.fileName()               # "page"
        
        # URL resolution
        baseUrl: URL = url.parse("https://example.com/base/")
        resolved: URL = baseUrl.resolve("../other/page.html")
        relativeTo: Text = baseUrl.relativeTo(resolved)
        
        # URL comparison
        sameOrigin: Bool = webUrl.isSameOrigin(builtUrl)
        authority: Text = webUrl.authority()  # "user:pass@example.com:8080"
        
        # Convert to string
        urlString: Text = webUrl.toString()
        withoutUserInfo: Text = webUrl.toStringWithoutUserInfo()
    }
}
```

## Network Libraries

### HTTP Client Library

Comprehensive HTTP client with 30+ methods:

```o2l
import http.client

Object HTTPClientExample {
    @external method useHTTPClient(): Void {
        # Simple requests
        response: HTTPResponse = client.get("https://api.example.com/users")
        
        if (response.isSuccess()) {
            body: Text = response.body()
            statusCode: Int = response.statusCode()  # 200
            System.println("Response: %s", body)
        }
        
        # Request with headers
        headers: Map<Text, Text> = {
            "Authorization": "Bearer token123",
            "Accept": "application/json",
            "User-Agent": "O²L-Client/1.0"
        }
        
        getResponse: HTTPResponse = client.get("https://api.example.com/data", headers)
        
        # POST request with JSON
        jsonData: Text = "{\"name\": \"John\", \"age\": 30}"
        postHeaders: Map<Text, Text> = {
            "Content-Type": "application/json",
            "Authorization": "Bearer token123"
        }
        
        postResponse: HTTPResponse = client.post("https://api.example.com/users", jsonData, postHeaders)
        
        # PUT and DELETE requests
        putResponse: HTTPResponse = client.put("https://api.example.com/users/1", jsonData, postHeaders)
        deleteResponse: HTTPResponse = client.delete("https://api.example.com/users/1", headers)
        
        # Advanced request configuration
        request: HTTPRequest = client.request()
            .url("https://api.example.com/upload")
            .method("POST")
            .header("Authorization", "Bearer token123")
            .timeout(30000)  # 30 seconds
            .followRedirects(true)
            .maxRedirects(5)
            .build()
        
        advancedResponse: HTTPResponse = client.execute(request)
        
        # File upload (multipart)
        uploadResponse: HTTPResponse = client.uploadFile(
            "https://api.example.com/upload",
            "file.txt",
            "field_name",
            headers
        )
        
        # Response handling
        responseHeaders: Map<Text, Text> = response.headers()
        contentType: Text = response.getHeader("Content-Type")
        contentLength: Long = response.contentLength()
        
        # Status checking
        isSuccess: Bool = response.isSuccess()      # 200-299
        isClientError: Bool = response.isClientError() # 400-499  
        isServerError: Bool = response.isServerError() # 500-599
        
        # Response body handling
        textBody: Text = response.body()
        bytes: Array<Byte> = response.bodyBytes()
        
        # Cookie handling
        cookies: List<Cookie> = response.cookies()
        sessionCookie: Cookie = response.getCookie("session")
        
        # Error handling
        if (response.isError()) {
            errorMessage: Text = response.errorMessage()
            exception: Exception = response.exception()
            System.println("HTTP Error: %s", errorMessage)
        }
        
        # Asynchronous requests (if supported)
        future: Future<HTTPResponse> = client.getAsync("https://api.example.com/data")
        asyncResponse: HTTPResponse = future.get()  # Block until complete
    }
}
```

### HTTP Server Library

Built-in HTTP server for web applications:

```o2l
import http.server

Object HTTPServerExample {
    @external method createServer(): Void {
        # Create server
        server: HTTPServer = server.create()
            .port(8080)
            .host("localhost")
            .build()
        
        # Simple route handlers
        server.get("/", (request: HTTPRequest, response: HTTPResponse) -> {
            response.setStatus(200)
            response.setHeader("Content-Type", "text/html")
            response.send("<h1>Welcome to O²L Server!</h1>")
        })
        
        server.get("/api/users", (request: HTTPRequest, response: HTTPResponse) -> {
            users: Text = "[{\"id\": 1, \"name\": \"Alice\"}, {\"id\": 2, \"name\": \"Bob\"}]"
            response.json(users)
        })
        
        # POST handler
        server.post("/api/users", (request: HTTPRequest, response: HTTPResponse) -> {
            body: Text = request.body()
            # Process user creation
            response.status(201).json("{\"id\": 3, \"message\": \"User created\"}")
        })
        
        # Route parameters
        server.get("/api/users/:id", (request: HTTPRequest, response: HTTPResponse) -> {
            userId: Text = request.param("id")
            user: Text = "{\"id\": " + userId + ", \"name\": \"User " + userId + "\"}"
            response.json(user)
        })
        
        # Query parameters
        server.get("/search", (request: HTTPRequest, response: HTTPResponse) -> {
            query: Text = request.queryParam("q")
            results: Text = "{\"query\": \"" + query + "\", \"results\": []}"
            response.json(results)
        })
        
        # Middleware
        server.use((request: HTTPRequest, response: HTTPResponse, next: NextFunction) -> {
            System.println("Request: %s %s", request.method(), request.path())
            next.call()  # Continue to next handler
        })
        
        # Static file serving
        server.static("/public", "./public")  # Serve files from ./public
        
        # Error handling
        server.onError((error: Exception, request: HTTPRequest, response: HTTPResponse) -> {
            response.status(500).json("{\"error\": \"Internal Server Error\"}")
        })
        
        # Start server
        server.start()
        System.println("Server running on http://localhost:8080")
        
        # Graceful shutdown
        Runtime.addShutdownHook(() -> {
            server.stop()
            System.println("Server stopped")
        })
    }
}
```

## Data Processing Libraries

### JSON Library

Comprehensive JSON processing (30+ methods):

```o2l
import json

Object JSONExample {
    @external method useJSON(): Void {
        # Parsing JSON
        jsonString: Text = "{\"name\": \"Alice\", \"age\": 25, \"active\": true}"
        parsed: JSONObject = json.parse(jsonString)
        
        # Auto-detection parsing
        autoDetected: JSONValue = json.parseAuto(jsonString)  # Detects object/array
        
        # Accessing values
        name: Text = parsed.getString("name")        # "Alice"
        age: Int = parsed.getInt("age")             # 25
        active: Bool = parsed.getBoolean("active")   # true
        
        # Safe access with defaults
        email: Text = parsed.getString("email", "no-email@example.com")
        score: Double = parsed.getDouble("score", 0.0)
        
        # Working with arrays
        arrayJson: Text = "[1, 2, 3, 4, 5]"
        array: JSONArray = json.parseArray(arrayJson)
        
        firstElement: Int = array.getInt(0)         # 1
        size: Int = array.size()                    # 5
        
        # Complex nested structures
        complexJson: Text = """
        {
            "user": {
                "name": "Alice",
                "contacts": {
                    "email": "alice@example.com",
                    "phone": "555-1234"
                }
            },
            "tags": ["developer", "o2l", "programming"]
        }
        """
        
        complex: JSONObject = json.parse(complexJson)
        
        # Nested access
        userEmail: Text = complex.getObject("user")
            .getObject("contacts")
            .getString("email")
        
        tags: JSONArray = complex.getArray("tags")
        firstTag: Text = tags.getString(0)          # "developer"
        
        # Path-based access (fixed navigation bug)
        emailByPath: Text = complex.getByPath("user.contacts.email")
        tagByPath: Text = complex.getByPath("tags[0]")
        
        # Building JSON objects
        builder: JSONObjectBuilder = json.objectBuilder()
        built: JSONObject = builder
            .put("id", 123)
            .put("name", "Bob")
            .put("active", true)
            .putObject("address", addressBuilder -> 
                addressBuilder
                    .put("street", "123 Main St")
                    .put("city", "Springfield")
            )
            .putArray("hobbies", arrayBuilder ->
                arrayBuilder.add("reading").add("coding").add("music")
            )
            .build()
        
        # JSON array building
        arrayBuilder: JSONArrayBuilder = json.arrayBuilder()
        builtArray: JSONArray = arrayBuilder
            .add(1)
            .add("two")
            .add(true)
            .addObject(objBuilder -> objBuilder.put("nested", "value"))
            .build()
        
        # Converting to strings
        jsonOutput: Text = built.toString()
        prettyJson: Text = built.toPrettyString()
        compactJson: Text = built.toCompactString()
        
        # Type checking
        isObject: Bool = parsed.isObject()
        isArray: Bool = array.isArray()
        hasKey: Bool = parsed.has("name")
        
        # Iteration
        keys: Set<Text> = parsed.keySet()
        keyIterator: Iterator<Text> = keys.iterator()
        while (keyIterator.hasNext()) {
            key: Text = keyIterator.next()
            value: JSONValue = parsed.get(key)
            System.println("Key: %s, Value: %s", key, value.toString())
        }
        
        # Array iteration
        for (index: Int = 0; index < array.size(); index = index + 1) {
            element: JSONValue = array.get(index)
            System.println("Element %d: %s", index, element.toString())
        }
        
        # Validation
        isValid: Bool = json.isValid(jsonString)
        validateResult: JSONValidationResult = json.validate(jsonString)
        
        if (!validateResult.isValid()) {
            error: Text = validateResult.getError()
            line: Int = validateResult.getErrorLine()
            System.println("JSON Error at line %d: %s", line, error)
        }
        
        # Schema validation (if supported)
        schema: JSONSchema = json.schema("{\"type\": \"object\", \"required\": [\"name\"]}")
        schemaResult: JSONValidationResult = schema.validate(parsed)
        
        # Converting from O²L objects
        person: Map<Text, Any> = {"name": "Charlie", "age": 28}
        fromMap: JSONObject = json.fromMap(person)
        
        numbers: List<Int> = [1, 2, 3, 4, 5]
        fromList: JSONArray = json.fromList(numbers)
        
        # Converting to O²L objects
        asMap: Map<Text, Any> = parsed.toMap()
        asList: List<Any> = array.toList()
    }
}
```

This comprehensive standard library provides all the essential functionality needed for modern application development, from basic I/O operations to advanced network programming and data processing.