**Definition:** Factory Method is a creational pattern where a parent class has a method to create an object, and **child classes decide** which object to make.

## **Simple Factory vs Factory Method**

|Simple Factory ([[Factory Design Pattern]])|Factory Method|
|---|---|
|One class with `if`/`switch`|One creator child per product|
|Not one of the 23 GoF patterns|GoF pattern|
|New type → edit the factory|New type → add a new creator class|

## **Solution**

```mermaid
classDiagram
    class ReportJob {
        <<abstract>>
        +run() void
        #createReport()* Report
    }
    class Report {
        <<interface>>
        +write() String
    }
    ReportJob <|-- PdfReportJob
    ReportJob <|-- ExcelReportJob
    Report <|.. PdfReport
    Report <|.. ExcelReport
    ReportJob ..> Report : uses
    PdfReportJob ..> PdfReport : creates
    ExcelReportJob ..> ExcelReport : creates
```

## **Implementation**

```java
import java.util.List;

interface Report { String write(); }
class PdfReport implements Report { public String write() { return "PDF report"; } }
class ExcelReport implements Report { public String write() { return "Excel report"; } }

abstract class ReportJob {
    // Common steps. They do not know the real report type.
    void run() {
        Report report = createReport();
        System.out.println("Saving " + report.write());
    }
    protected abstract Report createReport(); // factory method
}

class PdfReportJob extends ReportJob {
    protected Report createReport() { return new PdfReport(); }
}
class ExcelReportJob extends ReportJob {
    protected Report createReport() { return new ExcelReport(); }
}

public class Main {
    public static void main(String[] args) {
        for (ReportJob job : List.of(new PdfReportJob(), new ExcelReportJob())) job.run();
    }
}
```

**Output**

```text
Saving PDF report
Saving Excel report
```

## **When to Use**

- The parent has common steps, but the object used in one step changes.
- You write a library, and users must plug in their own objects.

**Avoid when** there are only a few types and no common steps. A simple factory is enough.

## **Real-World Examples**

- `Collection.iterator()`: each collection makes its own iterator.

**Remember:** Simple Factory = one method chooses. Factory Method = child class chooses.
