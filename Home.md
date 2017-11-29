Welcome to the SharpBatch wiki!

SharpBatch is a framework who help you to create and manage batch process.

## Define Batch
SharpBatch identify a clas as a batch on 3 mode
1. Using POCO : Class name who end with Batch is manage as a Batch class

```
public class Class1Batch
{
    public string Class1Method1()
    {
        return "Class1Method1";
    }

    private string Class1Method2()
    {
        return "Class1Method2";
    }

    public int Class1Method3(string parameter1)
    {
        return 13;
    }

}
```
2. Using Batch attribute : Class decorated with [Batch] attribute is managed as a Batch class

```
[Batch("Pippo")]
public class AttributeTest
{
    [BatchAction("vai")]
    public string go()
    {
        return "Started";
    }
}
```

3. Deriving from a Batch class : Class who derive from a Batch is managed as a Batch class

```
public class Class2Batch : Class1Batch
{
    public string Class2Method1()
    {
        return "Class2Method1";
    }

    private string Class2Method2()
    {
        return "Class2Method2";
    }

    public int Class2Method3(string parameter1)
    {
        return 213;
    }

}
```
## Call Batch