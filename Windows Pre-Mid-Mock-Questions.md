Windows Pre-Mock Questions Answers
---------------------------------------------------------------------
Q1. CHOOSING THE RIGHT SDLC MODEL
---------------------------------------------------------------------

Factors that drive the choice: project size and complexity, stability
of requirements, risk tolerance, team experience, budget/timeline, and
WHEN testing happens.

(A) Flight-control software for a commercial aircraft
    Recommended: WATERFALL (or SPIRAL)

    - Requirements are fixed. They come from aviation regulations and
      safety standards, so they will not change during development.
      Waterfall is sequential and suits clear, stable requirements.
    - Risk tolerance is almost zero. A failure can cost lives, so the
      project needs heavy documentation, formal reviews and
      verification of every phase before moving on.
    - Spiral is a good alternative because it is risk-driven: every
      loop has a Planning, Risk Analysis, Engineering and Evaluation
      step. This suits a large, high-risk system.
    - Testing: Waterfall tests late, which is a weakness. For a
      flight system this is handled by planning tests from the start
      (a V-model style, where each phase has a matching test phase).

(B) Food-delivery mobile app for a startup in a fast-changing market
    Recommended: AGILE / SCRUM (or RAD)

    - Requirements change fast because customers and competitors
      change fast. Agile adapts to change through short sprints.
    - Risk tolerance is higher. Releasing early and learning from
      real users matters more than perfect documentation.
    - Testing happens in every sprint, so feedback arrives early and
      the team can change direction cheaply.
    - RAD also fits, since prototypes can be shown to users quickly.

Summary table:

    Factor              | Flight control     | Delivery app
    --------------------+--------------------+----------------------
    Size / complexity   | Large, complex     | Small to medium
    Requirements        | Stable, fixed      | Rapidly changing
    Risk tolerance      | Very low           | Higher
    Testing             | Planned per phase  | Continuous, each sprint
    Best model          | Waterfall / Spiral | Agile-Scrum / RAD


---------------------------------------------------------------------
Q2. THE HIDDEN TRADE-OFFS OF RAD
---------------------------------------------------------------------

RAD promises speed by using rapid prototyping, time-boxed delivery,
heavy user involvement and reusable components, instead of long
upfront planning. The same choices create hidden costs:

1. Weak architecture -> reduced scalability.
   A prototype is built to be shown, not to carry thousands of users.
   Because there was no deep design phase, the structure was never
   made to scale. Growing it later often means a redesign.

2. Architectural (technical) debt.
   Quick shortcuts save time today but must be "paid back" later.
   Every new feature gets harder and more expensive to add.

3. Lack of deep risk analysis.
   With little planning, security, performance and reliability risks
   are discovered late, when they are costly to fix.

4. Time-boxing pressures quality.
   When the deadline is fixed, the team protects the date by cutting
   testing and design, not features.

5. High user availability needed.
   RAD depends on constant feedback. If users are not available, the
   prototype drifts away from the real need.

6. Needs skilled developers, and costs more for small projects.

Logical conclusion: in a large or mission-critical system (banking,
medical, aviation) failure is very expensive. The speed gained at the
start is lost through rework, failures and lost trust. RAD fits small,
low-risk, modular systems. Large systems need upfront planning and
risk analysis (Waterfall or Spiral).


---------------------------------------------------------------------
Q3. BALANCING SOFTWARE DEVELOPMENT PRINCIPLES
---------------------------------------------------------------------

The principles:
  DRY    - Don't Repeat Yourself: avoid duplication.
  KISS   - Keep It Simple, Stupid: avoid unnecessary complexity.
  YAGNI  - You Aren't Gonna Need It: don't build what isn't needed.
  SoC    - Separation of Concerns: split the program into sections,
           each with one job.

ANSWER: Yes. Trying too hard to follow DRY or Separation of Concerns
can violate KISS and YAGNI. These are guidelines, not goals. Applied
blindly, they create over-engineering: extra layers, interfaces and
classes for features that may never be needed.

Example: a program that only adds two numbers.

--- Simple version (follows KISS and YAGNI) ---

    using System;

    class Program
    {
        static int Add(int a, int b)
        {
            return a + b;
        }

        static void Main()
        {
            Console.WriteLine(Add(5, 3));
        }
    }

--- Over-engineered version ---

    using System;

    // An interface for operations that do not exist yet
    public interface IOperation
    {
        int Execute(int a, int b);
    }

    public class AddOperation : IOperation
    {
        public int Execute(int a, int b) { return a + b; }
    }

    // A factory when only one operation exists
    public class OperationFactory
    {
        public IOperation Create(string name)
        {
            if (name == "add") return new AddOperation();
            throw new ArgumentException("Unknown operation");
        }
    }

    // Many tiny "layers" for one small job
    public class InputService      { public int Read() { return 5; } }
    public class ValidationService { public bool IsValid(int x) { return true; } }
    public class OutputService     { public void Show(int r) { Console.WriteLine(r); } }

    public class CalculationService
    {
        private readonly OperationFactory _factory = new OperationFactory();
        public int Calculate(string op, int a, int b)
        {
            return _factory.Create(op).Execute(a, b);
        }
    }

    class Program
    {
        static void Main()
        {
            var input = new InputService();
            var validator = new ValidationService();
            var calc = new CalculationService();
            var output = new OutputService();

            int a = input.Read();
            int b = input.Read();
            if (validator.IsValid(a) && validator.IsValid(b))
                output.Show(calc.Calculate("add", a, b));
        }
    }

What went wrong:
  - KISS broken: seven classes and one interface for "a + b".
  - YAGNI broken: the interface and factory exist for operations
    nobody asked for.
  - DRY taken too far: forcing shared abstractions on code that only
    looks alike makes it hard to change later.
  - SoC taken too far: so many layers that following one simple task
    means jumping through many files.

Lesson: use a principle when the real need appears (for example,
extract shared code when it appears a third time), not in advance.


---------------------------------------------------------------------
Q4. THE ECONOMICS OF TESTING AND CODE QUALITY
---------------------------------------------------------------------

Why is the cost of fixing an error lowest early and highest after
deployment?

  Stage                 | What a fix means
  ----------------------+-------------------------------------------
  Requirements / Design | Edit a document or diagram. Cheap.
  Coding                | Change some code. Small rework.
  Testing               | Defect may have spread to many modules.
                        | Find, fix, retest all of them.
  After deployment      | Patch, redeploy, downtime, data damage,
                        | support calls, lost customers, possibly
                        | legal or safety consequences.

Key reason: defects COMPOUND. Later work is built on top of the early
mistake. A wrong requirement becomes a wrong design, then wrong code,
then wrong tests. Fixing the root forces rework at every later stage.
In Waterfall, testing happens late, so defects pile up unnoticed.

How modern practices keep the cost low:

  - TDD (Test-Driven Development): write the test first, then the
    code. A defect is caught within minutes of being written.
  - Continuous Integration: every commit is built and tested
    automatically, so integration problems appear immediately.
  - Peer code reviews: other developers catch logic errors, design
    flaws and security issues before code is merged.

Together they "shift testing left" (earlier), when errors are cheap.

TDD example (xUnit style):

    // Step 1 (RED): write the test first. It fails because Add
    // does not exist yet.
    public class CalculatorTests
    {
        [Fact]
        public void Add_TwoNumbers_ReturnsSum()
        {
            var calc = new Calculator();
            Assert.Equal(8, calc.Add(5, 3));
        }
    }

    // Step 2 (GREEN): write the minimum code to pass the test.
    public class Calculator
    {
        public int Add(int a, int b)
        {
            return a + b;
        }
    }

    // Step 3 (REFACTOR): clean the code; the test protects you.


---------------------------------------------------------------------
Q5. MSIL, JIT AND THE PLATFORM INDEPENDENCE PARADOX
---------------------------------------------------------------------

Compilation flow:

   C# / VB.NET source
          |  (language compiler)
          v
   MSIL + metadata, stored in an assembly (.exe / .dll)
          |  (JIT compiler inside the CLR, at run time)
          v
   Native machine code for the current CPU

MSIL is CPU-independent, so why are traditional .NET Framework
applications called platform-dependent on Windows?

  - A "platform" is the combination of OS and CPU.
  - MSIL cannot run by itself. It needs the CLR to execute it.
  - The CLR and class libraries of the traditional .NET Framework
    were built only for Windows, and they depend on Windows-specific
    services (GDI+, COM, registry, IIS, Windows Forms).
  - So the CODE is portable, but the RUNTIME and LIBRARIES it needs
    are tied to Windows.

How Mono changed this:

  - Mono is a third-party, cross-platform implementation of the CLR
    and class libraries (by Novell, now Micro Focus).
  - It provides a runtime for Linux, macOS and others, so the same
    MSIL can be JIT-compiled to native code on those systems.
  - Modern .NET continues the same idea.

Short answer: intermediate code is CPU-independent; the runtime and
libraries are OS-dependent. Mono supplies the runtime on other OSs.


---------------------------------------------------------------------
Q6. MANAGED VS. UNMANAGED CODE AND LANGUAGE INTEROPERABILITY
---------------------------------------------------------------------

Unmanaged (Win32) code:
  - Runs directly on the OS.
  - No memory protection and no type safety -> reliability and
    safety problems (leaks, buffer overruns, crashes).
  - No metadata.
  - Compiled to machine-dependent code, hard to port.

Managed code (runs under the CLR):

  Problem in unmanaged code    | CLR protection
  -----------------------------+----------------------------------
  Memory leaks, dangling ptrs  | Garbage collection
  Unsafe type use / bad casts  | Type safety
  Writing past array end       | Array bounds checking
  Uninitialized variables      | Compiler errors, zero-initialized
  No description of the code   | Metadata
  Unhandled errors             | Structured exception handling
  Untrusted code               | Security checks

Example of protection in C#:

    int[] numbers = new int[3];
    try
    {
        numbers[5] = 10;       // out of range
    }
    catch (IndexOutOfRangeException ex)
    {
        // CLR stops the bad write and throws an exception.
        // In unmanaged C, this could silently corrupt memory.
        Console.WriteLine("Blocked: " + ex.Message);
    }

C# + VB.NET in one application, without data conflicts:

  1. MSIL: both languages compile to the same intermediate language,
     so the CLR sees one kind of code, and assemblies from both can
     be linked into one program.
  2. CTS (Common Type System): defines one shared set of data types
     for every .NET language. Both languages' string types map to
     System.String, and all types derive from System.Object.

Example: C# class used from VB.NET.

    // C# library (MathLib.dll)
    public class Greeter
    {
        public string Greet(string name)
        {
            return "Hello " + name;
        }
    }

    ' VB.NET application referencing MathLib.dll
    Dim g As New Greeter()
    Dim msg As String = g.Greet("Abel")   ' String = System.String

The string passes between the two languages with no conversion
because both use the same underlying type.


---------------------------------------------------------------------
Q7. SOLVING "DLL HELL"
---------------------------------------------------------------------

The problem (before .NET): applications shared one DLL file in a
common folder. Installing App B with a newer version of the DLL
overwrote the old one, and App A, which needed the old version,
broke.

How .NET solves it:

  - ASSEMBLIES: each .exe/.dll is a self-contained unit and the
    smallest unit of deployment, with its own VERSION number.
  - MANIFEST / METADATA: stored inside the assembly. It lists the
    exact versions of the other assemblies it needs, so the CLR
    loads the right one.
  - STRONG NAMES: name + version + public key + digital signature.
    This makes a shared assembly's identity unique, so two
    different assemblies can never be confused or silently swapped.
  - GAC (Global Assembly Cache): a machine-wide store for SHARED
    assemblies. It can hold several versions of the same assembly
    at the same time. Only strong-named assemblies can go in it.
  - SIDE-BY-SIDE EXECUTION: App A uses v1.0 while App B uses v2.0,
    at the same time, with no overwriting.
  - PRIVATE ASSEMBLIES: kept in the application's own folder, so no
    other application can overwrite them.
  - Deployment is simple: copy the application folder; no complex
    registry registration.

Reading assembly version information in code:

    using System;
    using System.Reflection;

    class Program
    {
        static void Main()
        {
            Assembly asm = Assembly.GetExecutingAssembly();
            AssemblyName name = asm.GetName();

            Console.WriteLine("Name:    " + name.Name);
            Console.WriteLine("Version: " + name.Version);
            Console.WriteLine("Location: " + asm.Location);
        }
    }

NAMESPACE vs. ASSEMBLY (why they are not interchangeable):

  Namespace                         | Assembly
  ----------------------------------+--------------------------------
  LOGICAL grouping of classes       | PHYSICAL grouping (.exe / .dll)
  Organizes names, avoids clashes   | Unit of deployment, versioning
                                    | and security
  Can span several assemblies       | Can contain several namespaces

Example:

    namespace Company.Utilities { class Logger { } }   // logical
    // The compiled file "Utilities.dll" is the assembly (physical).

One describes how code is ORGANIZED; the other describes how it is
PACKAGED and DEPLOYED.


---------------------------------------------------------------------
Q8. ABSTRACTION IN DATA ACCESS: ADO.NET VS. ENTITY FRAMEWORK & LINQ
---------------------------------------------------------------------

Why raw DataSets and manual connections are error-prone:

  - You open and close connections yourself. Forgetting to close one
    leaks resources.
  - SQL is written as plain strings, so a typo in a table or column
    name is found only when the program runs.
  - You fill a DataSet, then convert rows to objects and back by
    hand, which is repetitive and easy to get wrong.
  - Database types and .NET types must be matched manually (nulls,
    casting).

--- ADO.NET (manual) ---

    using System.Data;
    using System.Data.SqlClient;

    var students = new List<Student>();
    using (var conn = new SqlConnection(connectionString))
    {
        conn.Open();                                   // manual
        var cmd = new SqlCommand(
            "SELECT Id, Name, Grade FROM Students WHERE Grade > 80", conn);
        var adapter = new SqlDataAdapter(cmd);
        var ds = new DataSet();
        adapter.Fill(ds);                              // DataSet

        foreach (DataRow row in ds.Tables[0].Rows)     // manual convert
        {
            students.Add(new Student
            {
                Id    = (int)row["Id"],
                Name  = (string)row["Name"],
                Grade = (int)row["Grade"]
            });
        }
    }

--- Entity Framework + LINQ (automatic) ---

    using (var db = new SchoolContext())
    {
        var students = db.Students
                         .Where(s => s.Grade > 80)     // LINQ query
                         .OrderBy(s => s.Name)
                         .ToList();                     // objects, ready to use
    }

What developers gain with Entity Framework (an ORM):
  - Tables map to .NET classes and rows to objects automatically.
  - Less boilerplate: no manual connections, commands or conversion.
  - Compile-time checking and IntelliSense (property names, types).
  - Higher level of abstraction: think in objects, not SQL.
  - Same code can work with different database systems.

LINQ standardizes querying: the same query style works on SQL
databases, XML and in-memory collections.

    int[] marks = { 55, 90, 72, 85 };
    var high = marks.Where(m => m > 80);     // collection
    // the same Where(...) style works on db.Students (SQL)
    // and on XElement data (XML)

Trade-offs:
  - Less control over the generated SQL; it may be less efficient
    than hand-tuned SQL.
  - Performance overhead for very large or complex queries.
  - Learning curve; harder to debug when you don't know which SQL
    is actually being run.
  - An extra mapping layer to configure and maintain.


---------------------------------------------------------------------
Q9. UNDER THE HOOD OF EVENT-DRIVEN PROGRAMMING
---------------------------------------------------------------------

A console app runs top to bottom from Main() and exits. A Windows
Forms app instead WAITS for events.

What happens when the user clicks a Button:

  1. MAIN LOOP: Application.Run(new Form1()) starts the message loop
     that waits for input.
  2. EVENT: the user clicks. The OS places a message in the
     application's message queue.
  3. The main loop takes the message and dispatches it to the
     correct control (the button).
  4. The button raises its Click EVENT.
  5. EVENT LISTENER: the handler that was subscribed with += is
     found in the event's list.
  6. DELEGATE: the event is built on a delegate, a type-safe
     reference to a method. It calls every subscribed method.
  7. EVENT HANDLER: your method runs.
  8. The handler ends and the loop returns to waiting.

Code:

    using System;
    using System.Windows.Forms;

    public class MainForm : Form
    {
        private Button button1 = new Button();
        private Label label1 = new Label();

        public MainForm()
        {
            button1.Text = "Click me";
            button1.Location = new System.Drawing.Point(20, 20);
            label1.Location  = new System.Drawing.Point(20, 60);

            // BIND the handler to the event (subscribe the listener)
            button1.Click += button1_Click;

            // Alternative: lambda expression
            // button1.Click += (sender, e) => label1.Text = "Clicked!";

            Controls.Add(button1);
            Controls.Add(label1);
        }

        // EVENT HANDLER (matches the EventHandler delegate signature)
        private void button1_Click(object sender, EventArgs e)
        {
            label1.Text = "Button was clicked!";
        }

        [STAThread]
        static void Main()
        {
            Application.EnableVisualStyles();
            Application.Run(new MainForm());   // starts the MAIN LOOP
        }
    }

How the concepts connect:
  Main loop  = waits for events and dispatches them.
  Event      = the signal that something happened (Click).
  Listener   = the subscription (+=) waiting for that event.
  Delegate   = the type-safe method pointer that is invoked.
  Lambda     = short way to write the handler inline.
  Handler    = the code that responds.

A console app is "I drive the program". A GUI app is "the user drives
the program, and my code responds".


---------------------------------------------------------------------
Q10. DESIGNING DESKTOP INTERFACES: SDI vs. MDI vs. EXPLORER
---------------------------------------------------------------------

NOTE: the end of this question was cut off in the photo, so this
answers the three scenarios and the part that is visible.

1. Quick unit-converter utility  ->  SDI (Single Document Interface)
   - Simple, single-task tool; one window is enough.
   - Same style as Calculator or Notepad.

    public class ConverterForm : Form
    {
        TextBox txtKm = new TextBox();
        Label lblMiles = new Label();
        Button btnConvert = new Button { Text = "Convert" };

        public ConverterForm()
        {
            btnConvert.Click += (s, e) =>
            {
                if (double.TryParse(txtKm.Text, out double km))
                    lblMiles.Text = (km * 0.621371).ToString("F2") + " mi";
            };
            // add controls and layout ...
        }
    }

2. Multi-tabbed financial spreadsheet editor, comparing multiple
   reports in one workspace  ->  MDI (Multiple Document Interface)
   - One parent container window with several child windows.
   - Shared menu and toolbar; like Excel or Word.

    // Parent form
    public class ParentForm : Form
    {
        public ParentForm()
        {
            IsMdiContainer = true;          // makes it an MDI parent
            Text = "Financial Editor";
        }

        private void OpenReport(string name)
        {
            var child = new ReportForm { Text = name };
            child.MdiParent = this;         // attach child to parent
            child.Show();
        }

        private void tileMenu_Click(object s, EventArgs e)
        {
            LayoutMdi(MdiLayout.TileVertical);   // compare side by side
        }
    }

3. Company employee directory organized by department hierarchy
   ->  EXPLORER interface
   - Hierarchical data: TreeView on the left (departments), and a
     ListView on the right (employees of the selected department).
   - Same style as Windows Explorer.

    public class DirectoryForm : Form
    {
        TreeView tree = new TreeView { Dock = DockStyle.Left, Width = 200 };
        ListView list = new ListView { Dock = DockStyle.Fill, View = View.Details };

        public DirectoryForm()
        {
            list.Columns.Add("Name");
            list.Columns.Add("Position");

            var hr = tree.Nodes.Add("Human Resources");
            var it = tree.Nodes.Add("IT");

            tree.AfterSelect += (s, e) =>
            {
                list.Items.Clear();
                // load employees of e.Node.Text here
                list.Items.Add(new ListViewItem(new[] { "Abel", "Developer" }));
            };

            Controls.Add(list);
            Controls.Add(tree);
        }
    }

What happens in an MDI application when the PARENT form is closed:
  All of its child forms are closed (unloaded) with it, because the
  children live inside the parent and cannot exist without it.
  You can handle FormClosing on the child to ask the user to save
  changes first:

    child.FormClosing += (s, e) =>
    {
        var r = MessageBox.Show("Save changes?", "Close",
                                MessageBoxButtons.YesNoCancel);
        if (r == DialogResult.Cancel) e.Cancel = true;   // stay open
    };

Container controls (Panel, GroupBox, TabControl, SplitContainer)
group and organize other controls inside a form. They are useful for
the three designs above, for example:
  - SplitContainer: the left/right split of the Explorer interface.
  - TabControl: the tabs inside a report window.
  - Panel / GroupBox: grouping the converter's input and output.

Send me the rest of Q10 and I will complete that part.

=====================================================================
 END
=====================================================================