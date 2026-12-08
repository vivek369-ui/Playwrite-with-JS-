   TS/PR:

               * JS (ES3 -ES6)* 
                 ESMAScript-(standerd (rule and regulation) to which all JS new  code must comply)
                 javascript want to the add new features in the JS code but it not possible because they are not follow the ESMAScipt standard to crate the TS 
                 
                * TS/PR (KT):
                     library  -->The Playwright library contains classes and methods and runs on Node.js. Therefore, we need to install Node.js to run Playwright tests written in JavaScript or TypeScript.
                        playwrite is a framework + (node.js)library  for the end to end testing. 
                        feature : 
                        chross browser (mulitple browser support)
                        cross platform (windows,mac & linux diff os)
                        cross lang (js, ts,java,python)
                        native app (downlaod form Play store dont directly test them)
                        test mobile web (surrport mobile testing for chrome & safari)
                        auto waith(redule the flakiness).
                        handles compelx elements : shadow dom, frames, parell execution in multiple browser faster.
                        built in report : HTML, json, thrid party reoprt Allure.
                        inspector : verifying locators in real times. 
                        code gen tool : record the action and genrate the script and convert in any supproted lang.
                        tracing(trace viewer) : captures screenshorts, records videos, retries flaky tests, and log steps automatically (capture alll the info to investigate the test failure)



                        
----------------------------------------------------PW--------------------------------------------------------------------

 Playwright : 
 
             architecture : 
              Lang ---> playwright APi(goto, locator, except)<--->WebSocket<--->Browser server---> Browser----> Application Under Test
              
              1.Lang-->to write the test (Ts,js,Python)
              2.playwright API-->  Provide High level APIs to control Browser
             3. WebSocket--> (duplex)communication protocol   through which layers can communicate. between client and browser server.
             4. Browser server & context:  server control the browser instance(run and manages the browser when parallel execution). context (isolate)store (cookies,session,cache)
             Real Browsers vs Rendering Engines
              • Chromium, firefox and webkit are rendering browser engines (Not real browsers).
              Real browsers are developed using rendering engines:
              For example:
              • Chromium engine is used in Google Chrome, Microsoft Edge, Brave and Opera.
              • Webkit engine is used in Safari.
              • Gecko engine is used in Firefox
              Real browsers developed on top of rendering browser engines by adding their own features, UI and
              privacy tools.
            
            Playwright environment setup :
            Pre-requisites
          1. Install Node.js latest 22.x, 24.x or 26.x
          2. Install VS Code
          3. Create and open a project folder in VSCode
          Install Playwright:
          npm init playwright@latest
          Creates folder structure along with(default one):
           • to write the test => tests/ folder
           * save the PW file => spec.ts
           * all playwright related package in the =>node modules->@playwrite\test
           * for configration the so many thinks like browser, paralle execution (contain playwright config setting)=> playwright.config.ts
           * to add all the dependances =>package.json(it's like a pom .xml in java to add the dependances)
            
            1. test/expect
            Playwright Test provides a `test` function to declare tests and `expect` function to write assertions. need to import
            1.1 test :  is a Playwright function that takes a test title and a callback function containing your test steps.
              import{test,expect} from "@playwright/test";
              Ex...>
                 - `test(title, body)`
                  --> test('basic test', async ({ page }) 
              * - `test(title, details, body)`
                 --> test('basic test', {tag: '@smoke'}, async ({ page }) 

                  * import { test, expect } from '@playwright/test'
                 * test('basic test', async ({ page }) => {
                 *   await page.goto('https://playwright.dev/');
                 * });
                  await doesn't mean “wait some fixed number of seconds.” It means wait for the Promise returned by goto() to settle according to Playwright's navigation behavior.
            1.2 Fixture ({ page }):  Playwright prepares something for me.
             page fixture = Playwright prepares a browser page/tab for my test.
             page.goto() = I tell that page which website to open.
             ({page})// ---->(fixture it's a global variable, because of that into the {})
             
-----------------------Terminal-Command----------------------------------------------------------

           * run playwright test => C:\TS_Test\PR_Day> npx playwright test ./tests/first.spec.ts
           * headed mode =>   C:\TS_Test\PR_Day>        npx playwright test  ./tests/example.spec.ts --headed
           *
           
              
1- LOCATORS :
          
           const loginButton = page.locator('#login');

            CSS Selector (most common) : 
                page.locator('#idName')          // by ID
                page.locator('.className')       // by class
                page.locator('button')           // by tag
                page.locator('input[name="q"]')  // by attribute
                
           XPath Selectors : 
               page.locator("//div[@class='item']");
               page.locator("(//a)[1]");

           Text Locator : 
                page.getByText("Login");
                page.getByText("Submit", { exact: true });
                page.locator('text=Login')
                page.getByText('Sign in')

           Locate multiple WebElement : 
                       page.$$(locator)
                
            Role Locator (recommended!) :
                page.getByRole('button', { name: 'Login' })
                page.getByRole('textbox', { name: 'Username' })
                page.getByRole('link', { name: 'Home' })

           Test ID Selectors:
                Playwright supports data-testid, data-test, and data-test-id.
                page.getByTestId("login-button");

         Label Selectors :
                page.getByLabel("Email");
                page.getByLabel("Password");

         Placeholder Selectors : 
                page.getByPlaceholder("Search");
                page.getByPlaceholder("Enter your email");

        Built_In_Locators : 
          await page.getByAltText("Australian Aboriginal flag");// alt attribut value (mostly used for the IMG)
          await page.getByPlaceholder("linktr.ee/yourname").focus//use placeholder attribute value(for the input filed)
          await page.getByRole('button', { name: 'Open language dropdown' });;// get implicit & explicit. get the web element base on that role like button,checkbox 
          //If there is NO role attribute, look at the HTML element. Many HTML elements have an implicit/default
          use tag and attribute=value for locate the element
          await page.getByText("Log in").click;// using inner text (used for the non interactive element)
          await page.getByLabel("");// using the lable tag inner value.
          await page.getByTitle("");//Allows locating elements by their title attribute.
          await page.getByTestId("")//You can locate the element by it's test id attribute.

          
2- InputBox & RadioButton & DropDown & check Box & assertion :

     Locator Methods → Find, interact with, or inspect elements.
     Assertion Methods: Used to validate whether the application is behaving as expected. These are used with expect().
  ## 1. Locator Methods

### A. Input Box Methods

| Method | Detailed description | Example |
|---|---|---|
| `fill()` | Replaces existing text with the supplied value in an editable input or textarea. | `await name.fill("Vivek");` |
| `clear()` | Removes all text from an editable input. | `await name.clear();` |
| `press()` | Sends a keyboard key or combination to the element, such as Enter, Tab, or Control+A. | `await name.press("Tab");` |
| `pressSequentially()` | Types characters one at a time, useful for inputs that react to individual keystrokes. | `await name.pressSequentially("Vivek");` |
| `click()` | Clicks the element; useful for focusing a field or opening a control. | `await name.click();` |
| `focus()` | Gives the element keyboard focus without clicking it. | `await name.focus();` |
| `blur()` | Removes keyboard focus, often triggering on-blur form validation. | `await name.blur();` |
| `inputValue()` | Reads the current value from an input, textarea, or select element. | `const value = await name.inputValue();` |
| `getAttribute()` | Reads an HTML attribute; returns `null` if the attribute does not exist. | `const max = await name.getAttribute("maxlength");` |

### B. Radio Button and Checkbox Methods

| Method | Detailed description | Example |
|---|---|---|
| `check()` | Ensures a checkbox or radio button is checked; does not toggle it off if already checked. | `await male.check();` |
| `uncheck()` | Ensures a checkbox is unchecked; **not supported for radio buttons**. | `await sports.uncheck();` |
| `setChecked(true)` | Ensures a checkbox or radio button is selected. | `await sports.setChecked(true);` |
| `setChecked(false)` | Ensures a checkbox is unchecked; cannot uncheck a radio button this way. | `await sports.setChecked(false);` |
| `isChecked()` | Immediately reads whether the checkbox or radio button is checked and returns a boolean. | `const selected = await male.isChecked();` |
| `click()` | Clicks the control; for a checkbox, this can toggle the checked state. | `await sports.click();` |

### C. Native Dropdown Methods

These methods work on native HTML `<select>` elements. Custom dropdowns such as React Select usually require clicking and selecting an option instead.
selectOption() works only with native HTML <select> elements.
Dropdown type	             HTML element	                  Playwright method
1.JQuery Normal dropdown       	<select>	                      selectOption()

2.React dropdown	   <input role="combobox">	              fill() + click() :
    await page.locator("#react-select-3-input").fill("Uttar Pradesh");
    await page.getByText("Uttar Pradesh", { exact: true }).click();
    
3. Custom dropdown(Bootstrap DD)	 <div> or other elements       click() + option selection  : 
   await page.locator('#react-select-3-input').click();
   await page.getByText("Uttar Pradesh", { exact: true }).click();

| Method | Detailed description | Example |
|---|---|---|
| `selectOption("IN")` | Selects the option whose HTML `value` is `IN`. | `await country.selectOption("IN");` |
| `selectOption({ label: "India" })` | Selects the option by its visible label. | `await country.selectOption({ label: "India" });` |
| `selectOption({ index: 1 })` | Selects the option at zero-based index 1 (second option). | `await country.selectOption({ index: 1 });` |
| `selectOption(["A", "B"])` | Selects multiple values in a `<select multiple>` element. | `await subjects.selectOption(["A", "B"]);` |

### D. Element Interaction Methods

| Method | Detailed description | Example |
|---|---|---|
| `click()` | Clicks an element after checking that it is actionable (for example, visible and enabled). | `await submit.click();` |
| `dblclick()` | Performs a double-click. | `await item.dblclick();` |
| `hover()` | Moves the mouse pointer over the element, useful for hover menus and tooltips. | `await menu.hover();` |
| `dragTo()` | Drags one element onto another locator. | `await source.dragTo(target);` |
| `scrollIntoViewIfNeeded()` | Scrolls the element into view when necessary. | `await submit.scrollIntoViewIfNeeded();` |
| `screenshot()` | Saves a screenshot of the matched element. | `await submit.screenshot({ path: "submit.png" });` |
| `waitFor()` | Waits for a locator state such as `visible`, `hidden`, `attached`, or `detached`. | `await submit.waitFor({ state: "visible" });` |

### E. Element State and Information Methods

| Method | Detailed description | Example |
|---|---|---|
| `isVisible()` | Checks whether the element is visible **at the time of the call**; returns a boolean. | `const visible = await submit.isVisible();` |
| `isHidden()` | Checks whether the element is hidden or absent; returns a boolean. | `const hidden = await submit.isHidden();` |
| `isEnabled()` | Checks whether the element is enabled; returns a boolean. | `const enabled = await submit.isEnabled();` |
| `isDisabled()` | Checks whether the element is disabled; returns a boolean. | `const disabled = await submit.isDisabled();` |
| `isEditable()` | Checks whether the element is editable; returns a boolean. | `const editable = await name.isEditable();` |
| `innerText()` | Reads rendered text from the element. | `const text = await heading.innerText();` |
| `textContent()` | Reads DOM text content, which can include text from hidden descendants. | `const text = await heading.textContent();` |
| `count()` | Counts the elements currently matching the locator. | `const total = await items.count();` |

### F. Locator Filtering and Indexing Methods

| Method | Detailed description | Example |
|---|---|---|
| `first()` | Narrows a locator to the first matching element. | `items.first()` |
| `last()` | Narrows a locator to the last matching element. | `items.last()` |
| `nth(0)` | Narrows a locator to the first matching element; indexing starts at zero. | `items.nth(0)` |
| `nth(1)` | Narrows a locator to the second matching element. | `items.nth(1)` |
| `filter({ hasText: "Vivek" })` | Keeps only matching elements containing the specified text. | `rows.filter({ hasText: "Vivek" })` |
| `locator("input")` | Finds matching descendant inputs inside the current locator. | `form.locator("input")` |
| `getByRole("button")` | Finds matching descendants based on their accessible role. | `form.getByRole("button")` |

> **Tip:** Prefer unique, meaningful locators over `nth()` where possible. A page layout change can alter element order.

## 2. Assertion Methods

Use locator assertions as `await expect(locator).matcher(...)`. Unlike state-checking methods such as `isVisible()`, Playwright's locator assertions automatically retry.

### A. Input Box Assertions

| Assertion | Detailed description | Example |
|---|---|---|
| `toBeVisible()` | Verifies the input is visible on the page. | `await expect(name).toBeVisible();` |
| `toBeHidden()` | Verifies the element is hidden or absent. | `await expect(name).toBeHidden();` |
| `toBeEnabled()` | Verifies the field is enabled. | `await expect(name).toBeEnabled();` |
| `toBeDisabled()` | Verifies the field is disabled. | `await expect(name).toBeDisabled();` |
| `toBeEditable()` | Verifies the field can be edited (not read-only or disabled). | `await expect(name).toBeEditable();` |
| `toBeEmpty()` | Verifies an input has no value, or an applicable element has no text. | `await expect(name).toBeEmpty();` |
| `toHaveValue()` | Verifies the current value of an input, textarea, or select. | `await expect(name).toHaveValue("Vivek");` |
| `toHaveAttribute()` | Verifies an HTML attribute has the expected value. | `await expect(name).toHaveAttribute("maxlength", "10");` |
| `toBeFocused()` | Verifies the element has keyboard focus. | `await expect(name).toBeFocused();` |
| `toHaveJSProperty()` | Verifies a JavaScript property on the element. | `await expect(name).toHaveJSProperty("readOnly", true);` |

### B. Radio Button and Checkbox Assertions

| Assertion | Detailed description | Example |
|---|---|---|
| `toBeChecked()` | Verifies the radio button or checkbox is selected. | `await expect(male).toBeChecked();` |
| `not.toBeChecked()` | Verifies the control is not selected. | `await expect(female).not.toBeChecked();` |
| `toBeEnabled()` | Verifies the control is enabled. | `await expect(male).toBeEnabled();` |
| `toBeDisabled()` | Verifies the control is disabled. | `await expect(male).toBeDisabled();` |
| `toBeVisible()` | Verifies the control is visible. | `await expect(male).toBeVisible();` |
| `toHaveAttribute()` | Verifies an attribute such as `value` or `type`. | `await expect(male).toHaveAttribute("value", "Male");` |
| `toBeChecked({ indeterminate: true })` | Verifies a checkbox is in the indeterminate (neither fully checked nor unchecked) state. | `await expect(box).toBeChecked({ indeterminate: true });` |

### C. Native Dropdown Assertions

| Assertion | Detailed description | Example |
|---|---|---|
| `toHaveValue("IN")` | Verifies the selected option's HTML value. | `await expect(country).toHaveValue("IN");` |
| `toHaveValues(["A", "B"])` | Verifies the selected values of a multiple-select element. | `await expect(subjects).toHaveValues(["A", "B"]);` |
| `toBeEnabled()` | Verifies the dropdown is enabled. | `await expect(country).toBeEnabled();` |
| `toBeDisabled()` | Verifies the dropdown is disabled. | `await expect(country).toBeDisabled();` |
| `toHaveCount(5)` | Verifies the locator matches five elements; apply to an **options locator**, not the dropdown itself. | `await expect(country.locator("option")).toHaveCount(5);` |

### D. Text and Element Assertions

| Assertion | Detailed description | Example |
|---|---|---|
| `toHaveText()` | Verifies the element's text matches the expected text. | `await expect(heading).toHaveText("Welcome");` |
| `toContainText()` | Verifies the element contains the specified text. | `await expect(message).toContainText("Success");` |
| `toHaveCount()` | Verifies the number of elements matching a locator. | `await expect(items).toHaveCount(3);` |
| `toHaveClass()` | Verifies the class attribute matches the expected string or pattern. | `await expect(button).toHaveClass(/active/);` |
| `toContainClass()` | Verifies that the class list contains the specified class or classes. | `await expect(button).toContainClass("active");` |
| `toHaveCSS()` | Verifies the computed CSS property value. | `await expect(button).toHaveCSS("display", "block");` |
| `toBeInViewport()` | Verifies the element is within the viewport. | `await expect(button).toBeInViewport();` |
| `toHaveId()` | Verifies the element's ID. | `await expect(button).toHaveId("submit");` |

> **Input tip:** Use `toHaveValue()` for text entered into `<input>` or `<textarea>`. Use `toHaveText()` or `toContainText()` for displayed text in elements such as `<div>`, `<span>`, or headings.

### E. Page-Level Assertions

These are used with `expect(page)`, not `expect(locator)`.

| Assertion | Detailed description | Example |
|---|---|---|
| `toHaveURL()` | Verifies the current page URL; accepts a string or regular expression. | `await expect(page).toHaveURL(/dashboard/);` |
| `toHaveTitle()` | Verifies the browser page's document title. | `await expect(page).toHaveTitle("Dashboard");` |   

3-Frame : 

         1 page.frameLocator() auto waited :  Locates an iframe using a selector and allows you to interact with elements inside it.
               const frame = page.frameLocator("#loginFrame");
               await frame.locator("#username").fill("admin");               
               await frame.locator("#password").fill("admin123");
               await frame.getByRole("button", { name: "Login" }).click();

               Return type: FrameLocator
               Important: You do not need to use await when creating a FrameLocator. Use await when performing actions such as click() and fill().

         2  page.frame() not auto waited:  Retrieves a frame using its name or URL. or  page.frames() :Returns all currently attached frames, including the main frame.
                           const frame = page.frame({
                   name: "loginFrame"  or     url: "https://example.com/login"
               });
               await frame?.locator("#username").fill("admin");
            
        3.  locator.contentFrame() :Converts an existing iframe Locator into a FrameLocator.
             const iframe = page.locator("#loginFrame");
               const frame = iframe.contentFrame();
               await frame.locator("#username").fill("admin");

               page.mainFrame()	Get the main frame
               frame.childFrames()	Get child frames inside a frame

4- Fixutre :
            
             * fixture make sure everything your test needs is ready before test start 
             * browser have a multiple context(incognito  or normal tab) is independent they don't share storage
                Browser(chrome application)--->Context(operate multiple independent session )---->Page( Tab,window,popup)

                   import { test, chromium } from "@playwright/test";
                   test("browser fixture", async ({browser})
                   est("browser fixture", async ({context})
                   test("browser fixture", async () => {
                    const browserLanuch = await chromium.launch();
                    const context1 = await browserLanuch.newContext();
                    const context2 = await browserLanuch.newContext();
                    const context_Page1 = await context1.newPage();
                    const context_Page2 = await context2.newPage();
                    await  context_Page1.goto("https://www.youtube.com/watch?v=zArw1kPTfC8");
                  await   context_Page2.goto("https://www.youtube.com/watch?v=zArw1kPTfC8");
                   await  context_Page1.waitForTimeout(5000);
                    await  context_Page2.waitForTimeout(50000);
                  });
                  
            1. Browser Context configuration options :
            These options are provided while creating a context.
            
               const context = await browser.newContext({
    // Configuration options
                  });
     import { test, expect, devices } from "@playwright/test";

    test("Browser Context - All Configurations", async ({ browser }) => {

    const context = await browser.newContext({

        // ==========================================
        // 1. SCREEN AND DEVICE CONFIGURATION
        // ==========================================

        // Load predefined desktop device settings
        ...devices["Desktop Chrome"],

        // Set visible browser page size
        viewport: {
            width: 1920,
            height: 1080
        },

        // Simulate screen resolution
        screen: {
            width: 1920,
            height: 1080
        },
        
        Test applications on simulated mobile and tablet configurations.
          ...devices["iPhone 13"]

        // Set pixel density
        deviceScaleFactor: 1,

        // Enable or disable mobile browser behaviour
        isMobile: false,

        // Enable or disable touch support
        hasTouch: false,

        // Customize browser identification
        userAgent: "PlaywrightAutomation/1.0",


        // ==========================================
        // 2. LOCATION AND LANGUAGE CONFIGURATION
        // ==========================================

        // Simulate Pune GPS location
        geolocation: {
            latitude: 18.5204,
            longitude: 73.8567,
            accuracy: 100
        },

        // Automatically grant browser permissions 
        permissions: [
            "geolocation",
            "notifications",
                "camera",
            "microphone"
        ],

        // Set language and regional preferences
        locale: "en-IN",

        // Set browser timezone
        timezoneId: "Asia/Kolkata",


        // ==========================================
        // 3. NETWORK AND SECURITY CONFIGURATION
        // ==========================================

        // Enable or disable internet connectivity
        offline: false,

        // Ignore HTTPS certificate errors test internal Dev, QA or Staging environments with self-signed or invalid SSL certificates.
        ignoreHTTPSErrors: false,

        // Add custom HTTP request headers
        extraHTTPHeaders: {
            "X-Environment": "QA",
            "X-Test-Type": "Automation"
        },

        // HTTP Basic Authentication
        // Requires an HTTP authentication protected site
        /* Access environments protected by HTTP Basic Authentication.
        httpCredentials: {
            username: "testuser",
            password: "testpassword",
            origin: "https://qa.example.com"
        },
        */

        // Configure network proxy
        // Requires an active proxy server
        /*
        proxy: {
            server: "http://localhost:8080",
            username: "proxyuser",
            password: "proxypassword",
            bypass: "localhost"
        },
        */

        // Allow or block service workers
        serviceWorkers: "block",

        // Client certificate authentication
        // Requires valid certificate files
        /*
        clientCertificates: [
            {
                origin: "https://qa.example.com",
                certPath: "./certs/client.pem",
                keyPath: "./certs/client-key.pem"
            }
        ],
        */


        // ==========================================
        // 4. AUTHENTICATION CONFIGURATION
        // ==========================================

        // Load saved login session
        // Requires an existing auth.json file
        /*
        storageState: "./auth.json",
        */


        // ==========================================
        // 5. RECORDING AND DOWNLOAD CONFIGURATION
        // ==========================================

        // Record video of test execution
        recordVideo: {
            dir: "videos/",
            size: {
                width: 1280,
                height: 720
            }
        },

        // Record network requests and responses
        recordHar: {
            path: "network/network.har",
            mode: "full",
            content: "embed"
        },

        // Automatically accept file downloads
        acceptDownloads: true,


        // ==========================================
        // 6. APPEARANCE AND ACCESSIBILITY
        // ==========================================

        // Simulate dark mode preference
        colorScheme: "dark",

        // Reduce animations
        reducedMotion: "reduce",

        // Enable or disable forced color mode
        forcedColors: "none",

        // Simulate higher contrast preference
        contrast: "more",


        // ==========================================
        // 7. GENERAL CONFIGURATION
        // ==========================================

        // Set common application URL
        baseURL: "https://example.com",

        // Enable or disable JavaScript
        javaScriptEnabled: true,

        // Bypass Content Security Policy
        bypassCSP: false,

        // Prevent ambiguous selector matching
        strictSelectors: true

     Controls the number of physical pixels used to represent one CSS pixel.
            deviceScaleFactor: 2

    }); 
    })

     
                   
-----------------------------------------------------------------TS--------------------------------------------------------------------

 installtion: 
 
         1. node.js (npm--> node package manager) and set the envirment variable
         2. TS compiler (npm install -g typescript) cmd
         3.  VSCode Editor
         4. Ts Executer to run the Ts file directly (npm install -g tsx)
           comand to run TS directly : (tsx Start_Day\F_Prog.ts)

Variables: 
          
          var, let, const 
         1. scop  :
          2type of scope in TS functioanl(var) & block scope(let, const) 
         A child block can access variables from its parent block, but a parent block cannot access variables declared inside its child block.
         Declare let/const in the function → Accessible everywhere inside that function, including nested blocks.
         Declare let/const inside a block (if, for, while, {}) → Accessible only inside that block.
          
         2. Declaration/value assignment : 
            var and let (we can declar without and initialize)
            const (we can not declar without and initialize)
            
         3. redeclration: 
         ex : 
              var name =30;
              var name =20;
         var allowed redeclration
         let and const not allow redeclration for code safety
         
         4. re-initialization\re-assignment: 
              var & let (re-assignmentallowed)
              const (re-assignment not allowed)
              
         5. hosting : 
            without declaring and assign variable we try to access.
            var : it shows undefine.
            let & const  : it shows not intitallize.
            
         
DataType/Loops : 
                    
      let age:number=30
     data type --> number
     annotation-->:number
     type inference--> (let age=30)automatically assgin the type base on value which we provided.
      console.log(typeof(passStatus))-> which type of datatype
      
      1. 2types of the DT : 
         premitive : (store singal value)number, string boolean, null, undefined , any, union type, void , unknown
         non-premitive :(store multiplae value) array, function,classes, interface, tuple
                   
      1.null : 
                    Intentionally empty.
                    let studentName:null=null;


      2.undefined : 
                   Variable exists, but value is not given yet.

      3. any : 
              any type of data allowed
                    let studentName:any=null;
                    studentName="raghav";
                    console.log(studentName);

     4. unknown : 
               also means we do not know the type yet.
               But it is safer than any.
               
     5. Union : 
             combine multiple type 
            let studentName:string |null| number=null;

     6. void : 
            used for the Fun that don't return anything
             function test():void
                {
                    let studentName:string |null| number=null;
                    studentName ="raghav";
                    console.log(studentName);
                    }test();

          
      7. Ternary Operator : 

            Ternary operator is a short form of if else.

                         Syntax:
                         
                         condition ? valueIfTrue : valueIfFalse;
                         
                         Example:
                         
                         let age: number = 13;
                         
                         let message: string = age >= 18 ? "Adult" : "Minor";
                         
                         console.log(message);
  
      8. Truthy and Falsy Values

               In JavaScript/TypeScript, some values behave like false.
               
               These are called falsy values:
               
               false
               0
               ""
               null
               undefined
               NaN :  return +"nextyear"; JavaScript tried to perform a number operation, but the value couldn't become a valid number.
                    
          
        **Loops**
         1. while Loop : 
                initialization
                while(condition)
                {
                statment;
                ++ or --
                }
                
          2. do While Loop :      
          Execute atlest once before checking the Codition
          do{
            statment;
            ++ or --
            } while(condition);

          3. for...of Loop
          for...of is easier when we want values from an array.
          
          let fruits: string[] = ["Apple", "Banana", "Mango"];
          
          for (let fruit of fruits) {
            console.log(fruit);
          }
          
          Output:
          Apple
          Banana
          Mango

Function\ Array 

       Function are the block of program, we can reuse several time 
      
       type of function  : 

       1. name functions :  where we declare and call a function by given name

                       function displayName(){
                   
                   let name: string = "John Doe";
                       console.log(name);
               }
               displayName();
               
       2.Anonymous Function: 
                    --> the variable name act as a function name. 
               let callFun = function(){}

             let firstFunction-->(to invok the function firstFunction()) = function (x: number, y: number):number-->return type{
              
              let name: string = "John Doe";
                  console.log(name);
              return x + y;
          }
          console.log(firstFunction(5, 10));                  

       3. arrow/Lamda function:

           --> the variable name act as a function name. 
          let callFun = ()=>{}
          
           if the function body cosists of only one statment
           then no need for the curly brackts and the return keywrod.
           
          4...Parameters in Functions: 

            parameters are values or arg passed to a function        

          ... optioanl Parameters in Function;
                                         ---> this is the optinal variable, if we dont pass any value, it dont have any problem  
           function green(name:string, cell?:number)
           - if we declaer the one parameter as a optional the following parameter should be optional, otherwise it shows complie error

          ...Default parameters in function

          function green(age:number, name:string="vivek")
              
          ....Rest Parameters 
           function green(age:number, ...name:string[])

    5. call Back function: 
                we can pass the the function as argument inside the another function and gets executed later
                // call back fun 
                function message()
                {
                    console.log("message");
                }
                //2. fun that take other fun as para
                function paraent(test:()=>void)
                {
                console.log("tes");
                test();
                }
                paraent(message);
                
                function callback(parameter1: Type1, parameter2: Type2): ReturnType {
                // callback code
            }
            
            function parent(cb: (parameter1: Type1, parameter2: Type2) => ReturnType): void {
                cb(value1, value2);
            }
            
            parent(callback);

      **Array**



  Class\Object

              . An object is a collection of related data stored as key-value pairs.      
              .object contains variable & methods
              . Object contains properties and behaviour.
          Ex. 
                 ------> Object    --->properties/variable
                 Employ-->      Name, Designation, salary 
                                bonus(), getdetails(), setdetails()
                                 -------------->method/behaviour
               diff way to crate the object:

               1. using 'object' type - directly define the value for variable.
               
                                     -----> if i add object here, then we only store key value pair and if not add, then it allow the method inside the {}
                      let secDetalis= {
                       name: "Jane Doe",
                       age: 25,
                       city: "New York",
                       ----------------------------> crate function inside the object is called method. and it crate in Key value pair
                       getDetails:function:string()
                       { 
                       return`${this.name}, ${this.city}};  
                       }
                       // modify the value 
                        secDetails.ity="jalna";
                        //access the object
                       console.log(secDetails.name);
                       console.log(prima.getDetails());
                       console.log(prima["age"]);

                 
               2. Inline type Object - we also define the datatype for variable (TS).

                      Objects and arrays are stored by reference.
                       after initilization we can add more value
             
               let secDetalis: {
                   name: string,
                   age: number| string,
                   city: string,
                   getSummery:()=>string
               } = {
                   name: "Jane Doe",
                   age: 25,
                   city: "New York",
                   getSummery:function()     
                   {
                    return`${this.name}`;
                   }
               };
               
               3. Using type aliases(ts/js) - 
                         {custom datatype } crate once and use multiple time

          type UserId = number;
               
               UserId is another name (alias) for the number type.

              | Keyword         |    Meaning                           |
               | -------------- | ----------------------------------- |
               | `type`         | Keyword used to create a type alias |
               | `AliasName`    | Custom name chosen by the developer |
               | `=`            | Assigns the original type           |
               | `ExistingType` | Any valid TypeScript type           |

                                   type data ={
                              name:string,
                              age:number,
                              isactive:boolean,
                              }
               
               let user:data={
                   name:"john",
                   age:30,
                   isactive:true
               }
               for(let key in user){
                   console.log(user[key as keyof data]);
               }

                
             * type ID = number;
             let employe Id: ID = 101;
            * type ID = number | string;
             let id1: ID = 101;
            let id2: ID = "EMP101";
               
               4. using the classes -

               constructor use for assign data and method used for display the data

               class contains the : constructor , method, properties (variable name)
               
            class Details{
               --------------> the instance must be initialization or added in the construction
               name:string="vivek";
               num:number=3424;
               ------------------> Read only property(can only be assign once)
               readonly sid:number;
               ----------> its a share between all objects if we modifiy in object it reflect on the all objects. we can directly access using class name
               static schoolNmae:sring ="sb";
               -------------> varibale and method not only belong to class also to the obj because of that not access using .this , ass using the class name directly
               static demo(){
               
               }
                dataq()
              {
          console.log ("data function");
          console.log(this.name, this.num)
          }
          }
          
           let  data  = new Details();
          data.dataq();

           new Student(...) → Creates the object (constructor runs automatically).
           access.scoreCardAccess() → Uses that object to run one of its methods manually.

         4.3 method overloading and constructor overloading:

          1 constructor : 
           A constructor is a special method named constructor.
            It runs automatically when you create an object with new.
            It is mainly used to:
            Initialize properties.
            Accept values while creating objects.
            Perform one-time setup or initialization.
            A class can have only one constructor in TypeScript.
             - multiple sig of consructor but implimentaion match with the bith constructor
           class calculator{
            constructor();
            constructor(a:number,b:number);
            constructor(a?:number, b?:number) {  
        if(a!=undefined && b!=undefined)
        {
            console.log("correct")
        }
        else{
            console.log("false");
        }
    }
    }
    let execute = new calculator(4,2);
    let execute1 = new calculator();

      2. method overloading: 
        one method can be called with different types or different numbers of arguments.
        multiple signatures + one implementation.
        class methodOverload{
            firstMethos(name:string,id:number):void;
            firstMethos(name:string,id:number,code:string):void;
            firstMethos(name:string,id:number,code?:string):string
            {
                 if(this.firstMethos!=undefined)
                 {
                    console.log("its true");
                 }
                 return ""+name+id;
            } 
        }
        let execute = new methodOverload()
        console.log(execute.firstMethos("3",4))

        3. inheritance : 
                              ----> ()use parent class as a type when we want to access the properties and method belong to only both child and parent class
         let printFamilyDetails:Employe = new EmployeFamily();
                            
        super(): user to invoke immediate parent class constructor.
        constructor()
          {
            super()
          }
        super:used to invoke immediate parent class method. not invoke the parent class prorty
            calculatebonus(){
           super.callEmploye();
             return 3;
         }
         use the property of other class using "extends"
         a subclass/child class can provide a specific implementation of a method that is already defined in the superclass.
         the method must have a same name, return type, and parameter.


         4. interface: 
                 it's a way to define the structure of object. 
                 interface contains the properties and methods.
                 it's like blue print of object.
                 interface having the abstract method no implimentation only declration.
                    interface data{
                    Properties,
                    abstract methods 
                    }

                    1 regular,optioanl, Readonly properties.
                    2 function types 
                    3. Extending interface 
                    4. class implement interface.f

                     interface persone
                           {
                              name:string;
                              age:number;
                              id?:number;  //optional property
                              readonly blodgroup?:string //read only to prevent modification
                              display():void; //absract method
                              displayalldata?():void; //absract optional method
                           }
                          
                           let employe:persone={
                              name:"vivek",
                              age:34,
                             display() {
                                 console.log("abstract method");
                             }
                           }
                           let employe1:persone={
                              name:"sham",
                              age:43,
                              id:234,
                            display() {
                                 console.log("abstract method 2");
                             }
                           }
                          console.log(employe.age,employe.name);
                          console.log(employe1.name,employe1.id);
                          employe.display();


                  inerface to interfcace :

                         interface god { 
                            name:string;
                            age?:number;
                        }
                        
                        
                        interface evil extends god 
                        {
                            evilName:string;
                        }
                        
                        let humen:evil={
                            name:"ram",
                            evilName:"ravan"
                        }
                        
                        console.log(humen.name,humen.evilName);

                        interface to class (implements): 
                            interface animal { 
                            name:string;
                            sound():void;
                            }
                            class dog implements animal{
                            name:string;
                            constructor(name:string)
                            {
                            this.name=name;
                            }
                            sound()
                            {
                            console.log("break")
                            }
                        }

                         interface support multiple inheritance: 

                                                 interface Employee {
                                                  name: string;
                                              }
                                              
                                              interface Manager {
                                                  teamSize: number;
                                              }
                                              
                                              class Person implements Employee, Manager {
                                                  name = "Vivek";
                                                  teamSize = 10;
                                              }
                                              let acess = new Person();
                                              console.log(acess.name);


                        IMP :  For more advanced cases, TypeScript supports mixins, where you combine behavior from multiple classes.

                        Class → can extend only ONE class.
                        Class → can implement MULTIPLE interfaces.
                         class Student extends Person implements Employee, Manager {
                                              // ...
                                          }

  Modules: 
         
              it contains the reusable method, classes, functions.
              it is used for crate the Utility files.
             module :  export class Employe
                     ---->class name or  the name of what we want to import   
            import { Employe } from "./classObjThree";
                                      ------> file name

    
        -------------------- --------------tuples------------
         is simpler like array but in that we can store (hetrogeneous)diff diff type of data

         let allData:[string,number]=["d",3,0];

          //accessing tuple elements
          console.log(allData[0]);
          console.log(allData[1]);
          console.log(allData[2]);
          
          // add element to tuple
          allData.push(4);
          console.log(allData);
          
          //removing element from tuple, it removes the last element added to the tuple
          allData.pop();
          console.log(allData);   
          
          // updateing tuple element
          allData[0]="dinesh";
          console.log(allData);  


