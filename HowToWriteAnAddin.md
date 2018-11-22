## Naming conventions

Fody provides you with a set of tools that simplify the building of a weaver addin. 
To benefit from of all the functionality, you have to follow this naming conventions:

|                  | | 
|------------------|-|
| Repository Name: | https://github.com/MyOrganization/MyAddin.Fody |
| Solution Name:   | MyAddin.Fody |
| Weaver project Name: | MyAddin.Fody |
| Weaver runtime project name: | MyAddin |


## Building a weaver from the scratch

Create a solution with two projects, a `Directory.Build.props` file and an `appveyor.yml` file:

![Sample-Solution1.png](Sample-Solution1.png)

 * In this sample the '.props' have been splitted into two files, to have the project independent settings separated.

---
MyAddin.csproj: 
- In this project you can host attributes that users apply to their code to control your addin. 
- This project also generates your final NuGet package.
- This project must references the `FodyPackaging` package.
- The target frameworks depend on what targets you weaver can support (see [Supported Runtimes And Ide](SupportedRuntimesAndIde))
```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFrameworks>net40;netstandard1.0;netstandard2.0</TargetFrameworks>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="FodyPackaging"
                      Version="3.2.17"
                      PrivateAssets="All"/>
    <PackageReference Include="Fody"
                      Version="3.2.17"
                      PrivateAssets="None"/>
  </ItemGroup>

</Project>
```

---
MyAddin.Fody.csproj: 
- This project contains your weaving code.
- This project must references the `FodyHelpers` package.
- Target frameworks should be .Net4.6 and Netstandard 2.0.
```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFrameworks>net46;netstandard2.0</TargetFrameworks>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="FodyHelpers"
                     Version="3.2.17" />
  </ItemGroup>

</Project>
```

---
Directory.Build.props
- This file contains the project specific properties like name and version.
- It imports the `Common.props`
```xml
<?xml version="1.0" encoding="utf-8"?>
<Project>

  <PropertyGroup>
    <Copyright>Copyright Me 2018. Distributed under the MIT License.</Copyright>
    <Product>MyAddin.Fody</Product>
    <Version>1.0</Version>
    <Description>What my addin does.</Description>
  </PropertyGroup>

  <Import Project="Common.props" />

</Project>
```

---
Common.props
- This file contains properties that apply to any weaver of your organization.
- It contains some common stuff that you may not need in all cases, but can be simply ignored.
```xml
<?xml version="1.0" encoding="utf-8"?>
<Project>

  <PropertyGroup>
    <Authors>Me</Authors>
    <Company>My Company</Company>
    <Title Condition="'$(Title)' == ''">$(Product)</Title>
    <PublishRepositoryUrl>true</PublishRepositoryUrl>
    <GitHubOrganization>MyNameAtGithub</GitHubOrganization>
  </PropertyGroup>

  <PropertyGroup Condition="'$(TargetFramework)' == 'net40-client'">
    <TargetFrameworkIdentifier>.NETFramework</TargetFrameworkIdentifier>
    <TargetFrameworkVersion>v4.0</TargetFrameworkVersion>
    <TargetFrameworkProfile>client</TargetFrameworkProfile>
  </PropertyGroup>

  <PropertyGroup Condition="'$(TargetFramework)' == 'portable40-net40+sl5+win8+wp8+wpa81'">
    <TargetFrameworkIdentifier>.NETPortable</TargetFrameworkIdentifier>
    <TargetFrameworkVersion>v4.0</TargetFrameworkVersion>
    <TargetFrameworkProfile>Profile328</TargetFrameworkProfile>
    <DefineConstants>$(DefineConstants);PORTABLE</DefineConstants>
  </PropertyGroup>

  <ItemGroup Condition="'$(TargetFramework)' == 'portable40-net40+sl5+win8+wp8+wpa81'">
    <Reference Include="System" />
    <Reference Include="System.Core" />
  </ItemGroup>

  <ItemGroup>
    <PackageReference Include="JetBrains.Annotations" Version="2018.2.1" PrivateAssets="All" />
    <PackageReference Include="Microsoft.SourceLink.GitHub" Version="1.0.0-beta-63127-02" PrivateAssets="All" />
  </ItemGroup>

  <ItemGroup>
    <WeaverFiles Include="$(SolutionDir)$(SolutionName)\bin\$(Configuration)\Net46\$(SolutionName).dll" />
  </ItemGroup>

  <ItemGroup>
    <TfmSpecificPackageFile Include="build\*" PackagePath="build" />
  </ItemGroup>

</Project>
```

---
appveyor.yml
- this file enables you to setup CI builds on [AppVeyor](https://www.appveyor.com/) with only a few clicks.
```yml
image: Visual Studio 2017
configuration: Release
platform: Any CPU
install:
- cmd: git submodule update --init --recursive
build_script:
- cmd: MSBuild -restore /p:Configuration=Release /verbosity:minimal
artifacts:
- path: nugets/*.nupkg
```

---

Now the scaffold has been set up. This solution creates a nuget package including all neccessary files.


## The weaver assembly

 * The weaver assembly is the assemly suffixed with ".Fody". 
 * It should not have any runtime dependencies (excluding Mono Cecil); runtime dependencies should be combined using e.g. [ILMerge](http://research.microsoft.com/en-us/people/mbarnett/ilmerge.aspx) and the `/Internalize` flag.
 * The assembly must contain a public class named 'ModuleWeaver'. The namespace does not matter.


#### The ModuleWeaver Class 

Add a public class named 'ModuleWeaver', which derives from the `BaseModuleWeaver` class provided by the `FodyHelpers` assembly, to the project . 

See also [ModuleWeaver](ModuleWeaver)


#### Configuration via FodyWeavers.xml

This file exists at a project level in the users target project and is used to pass configuration to the 'ModuleWeaver'.

So if the FodyWeavers.xml file contains the following

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Weavers>
  <Virtuosity MyProperty="PropertyValue"/>
</Weavers>
```

The Config property of the ModuleWeaver will be an XElement containing

```xml
<Virtuosity MyProperty="PropertyValue"/>
```


### Supporting intellisense for FodyWeavers.xml

To simplify configuration Fody will create or update a schema file (FodyWeavers.xsd) for every FodyWeavers.xml during compile, 
containing all detected weavers. Every weaver now can provide a schema fragment describing it's individual properties and content
that can be set. This file must be part of the weaver project and named `<project name>.xcf`.
It contains the element describing the type of the configuration node. 
The file must be published side by side with the weaver file; however FodyPackaging will configure this correctly, you just have to 
provide the file.

Sample content of the `Virtuosity.Fody.xcf`:

```xml
<xs:complexType xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:all>
    <xs:element name="Content" type="xs:string" minOccurs="0" maxOccurs="1">
      <xs:annotation>
        <xs:documentation>This is the documentation for the content</xs:documentation>
      </xs:annotation>
    </xs:element>
  </xs:all>
  <xs:attribute name="MyProperty" type="xs:string">
    <xs:annotation>
      <xs:documentation>This is the documentation for my property</xs:documentation>
    </xs:annotation>
  </xs:attribute>
  <xs:attribute name="AnotherProperty" type="xs:string" >
    <xs:annotation>
      <xs:documentation>This is the documentation for another property</xs:documentation>
    </xs:annotation>
  </xs:attribute>
</xs:complexType>
```

Fody will then combine all `.xcf` fragments with the weavers information to the final `.xsd`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Weavers">
    <xs:complexType>
      <xs:all>
        <xs:element name="Virtuosity" minOccurs="0" maxOccurs="1">
          <xs:complexType>
            <xs:all>
              <xs:element name="Content" type="xs:string" minOccurs="0" maxOccurs="1">
                <xs:annotation>
                  <xs:documentation>This is the documentation for the content</xs:documentation>
                </xs:annotation>
              </xs:element>
            </xs:all>
            <xs:attribute name="MyProperty" type="xs:string">
              <xs:annotation>
                <xs:documentation>This is the documentation for my property</xs:documentation>
              </xs:annotation>
            </xs:attribute>
            <xs:attribute name="AnotherProperty" type="xs:string">
              <xs:annotation>
                <xs:documentation>This is the documentation for another property</xs:documentation>
              </xs:annotation>
            </xs:attribute>
          </xs:complexType>
        </xs:element>
        <xs:element name="NullGuard" minOccurs="0" maxOccurs="1" type="xs:anyType" />
        <xs:element name="JetBrainsAnnotations" minOccurs="0" maxOccurs="1" type="xs:anyType" />
      </xs:all>
      <xs:attribute name="VerifyAssembly" type="xs:boolean">
        <xs:annotation>
          <xs:documentation>'true' to run assembly verification on the target assembly after all weavers have been finished.</xs:documentation>
        </xs:annotation>
      </xs:attribute>
      <xs:attribute name="VerifyIgnoreCodes" type="xs:string">
        <xs:annotation>
          <xs:documentation>A comma separated list of error codes that can be safely ignored in assembly verification.</xs:documentation>
        </xs:annotation>
      </xs:attribute>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

## How to deploy Addins

Addins are usually deployed as NuGet packages: [Deploying Addins As Nugets](DeployingAddinsAsNugets).