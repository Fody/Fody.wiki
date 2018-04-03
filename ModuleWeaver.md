## ModuleWeaver Class 

 * Should inherit from `BaseModuleWeaver`
 * The class should be public, instance and not abstract.
 * Have an empty constructor.

For example the minimum class would look like this

```
public class ModuleWeaver : BaseModuleWeaver
{
    public override void Execute()
    {
        var objectType = FindType("System.Object");
        var objectImport = ModuleDefinition.ImportReference(objectType);
        ModuleDefinition.Types.Add(new TypeDefinition("MyNamespace", "MyType", TypeAttributes.Public, objectImport));
    }

    public override IEnumerable<string> GetAssembliesForScanning()
    {
        yield return "mscorlib";
        yield return "System";
    }
}
```