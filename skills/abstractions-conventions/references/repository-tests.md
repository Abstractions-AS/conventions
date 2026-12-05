# The repository's own tests

Tests of the repository itself, which the conventions require: every file that no project owns is a solution item, every package has its README, and
every package is a page of the documentation library, whose navigation is up to date. Copy them into the test project, fill in the names, and keep the
messages, which say what to do. They run in the repository's test project (MSTest 4), with its root in the assembly metadata:

```xml
<!-- the test project: the root of the repository, which the tests read the files from -->
<ItemGroup>
  <AssemblyMetadata Include="RepoRoot" Value="$(RepoRoot)" />
</ItemGroup>
```

## `Repository.cs`

```csharp
using System.IO;
using System.Linq;
using System.Reflection;

namespace Tests.Example;

/// <summary>The repository's files, which the tests read: its root, written into the test assembly by the project file.</summary>
internal static class Repository
{
    /// <summary>The root of the repository.</summary>
    public static string Root { get; } = typeof(Repository).Assembly.GetCustomAttributes<AssemblyMetadataAttribute>().First(a => a.Key == "RepoRoot").Value;

    /// <summary>The path of a file or folder of the repository, from its root.</summary>
    public static string PathOf(params string[] parts)
        => Path.Combine([Root, .. parts]);

    /// <summary>The project files in src/, each a package: <c>src/&lt;name&gt;/&lt;name&gt;.csproj</c>, as the conventions name them (PackageTests checks it).</summary>
    public static string[] ProjectFiles
        => Directory.GetFiles(PathOf("src"), "*.csproj", SearchOption.AllDirectories);

    /// <summary>The ids of the packages: the names of the project files in src/.</summary>
    public static string[] Packages
        => [.. ProjectFiles.Select(Path.GetFileNameWithoutExtension)];
}
```

## `SolutionItemsTests.cs`

The files of the item folders as the working tree has them, without what git ignores (`git ls-files --cached --others --exclude-standard`, keeping only
the files that exist), so that the answer is right before a commit too. Not `.claude/skills` or `.agents/skills`, which the build writes.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Linq;
using System.Xml.Linq;

using Microsoft.VisualStudio.TestTools.UnitTesting;

namespace Tests.Example;

[TestClass]
public sealed class SolutionItemsTests
{
    // the folders whose files are solution items: all of them, or only the files at its top, where its folders are projects (tests, tools, analyzers).
    // "" is the root, whose files are in "Solution Items" (the solution itself is not one). Add the repository's own (as a folder of shared test files,
    // tests/Shared, whose top is one level further down).
    private static readonly (string Folder, bool Recursive)[] ItemFolders =
        [("", false), ("assets", true), ("docs", true), ("proposals", true), ("skills", true), ("tests", false), ("tools", false)];

    private static List<(string Folder, string Path)> Items()
    {
        var solution = XDocument.Load(Repository.PathOf("Example.slnx"));
        return [.. solution.Descendants("File").Select(f => ((string)f.Parent?.Attribute("Name"), (string)f.Attribute("Path")))];
    }

    private static IEnumerable<string> FilesOnDisk()
    {
        var git = new ProcessStartInfo("git", "-c core.quotepath=off ls-files --cached --others --exclude-standard") { WorkingDirectory = Repository.Root, RedirectStandardOutput = true };
        using var process = Process.Start(git);
        var files = process.StandardOutput.ReadToEnd().Split('\n', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
        process.WaitForExit();
        // without git (as in a container), there would be no files, and nothing checked
        Assert.AreEqual(0, process.ExitCode, "git ls-files failed: the test reads the repository's files through git");

        return files.Where(f => File.Exists(Repository.PathOf(f)) && !f.EndsWith(".slnx", StringComparison.OrdinalIgnoreCase)
            && ItemFolders.Any(i => i.Folder.Length == 0
                ? !f.Contains('/')
                : f.StartsWith(i.Folder + "/", StringComparison.Ordinal) && (i.Recursive || f.Count(c => c == '/') == i.Folder.Count(c => c == '/') + 1)));
    }

    [TestMethod]
    public void Files_OfTheItemFolders_AreSolutionItems()
    {
        HashSet<string> listed = new(Items().Select(i => i.Path), StringComparer.OrdinalIgnoreCase);

        List<string> missing = [.. FilesOnDisk().Where(f => !listed.Contains(f)).Order(StringComparer.Ordinal)];

        Assert.IsEmpty(missing, $"Add these files to the .slnx, in the solution folder of their folder: {string.Join(", ", missing)}");
    }

    [TestMethod]
    public void SolutionItems_Exist()
    {
        List<string> gone = [.. Items().Select(i => i.Path).Where(p => !File.Exists(Repository.PathOf(p)))];

        Assert.IsEmpty(gone, $"Remove these files from the .slnx, as they no longer exist: {string.Join(", ", gone)}");
    }

    [TestMethod]
    public void SolutionItems_AreInTheSolutionFolderOfTheirFolder()
    {
        List<string> misplaced =
        [
            .. Items()
                .Where(i => !string.Equals(i.Folder, i.Path.Contains('/') ? $"/{i.Path[..i.Path.LastIndexOf('/')]}/" : "/Solution Items/", StringComparison.OrdinalIgnoreCase))
                .Select(i => $"{i.Path} (in {i.Folder})"),
        ];

        Assert.IsEmpty(misplaced, $"These files are not in the solution folder of their folder: {string.Join(", ", misplaced)}");
    }
}
```

## `PackageTests.cs`: every package is named after its folder, and has its README

```csharp
// src/<name>/<name>.csproj: a project whose file is not named after its folder is a package that the other tests would not see under its folder's name
[TestMethod]
public void Packages_Each_IsNamedAfterItsFolder()
{
    List<string> misnamed =
    [
        .. Repository.ProjectFiles
            .Where(f => Path.GetFileNameWithoutExtension(f) != Path.GetFileName(Path.GetDirectoryName(f)) || Path.GetDirectoryName(Path.GetDirectoryName(f)) != Repository.PathOf("src"))
            .Select(f => Path.GetRelativePath(Repository.Root, f)),
    ];

    Assert.IsEmpty(misnamed, $"A project in src/ is src/<name>/<name>.csproj, named after its package: {string.Join(", ", misnamed)}");
}

[TestMethod]
public void Packages_Each_HasItsReadme()
{
    var packages = Repository.Packages;

    Assert.IsNotEmpty(packages);
    foreach (var package in packages)
        Assert.IsTrue(File.Exists(Repository.PathOf("docs", "packages", package + ".md")), $"{package} has no docs/packages/{package}.md");
}
```

## `Documentation/DocumentationTests.cs`: the pages and the library

The test project references the documentation library (`tools/Example.Documentation`), whose static class declares the library and its sections.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;

using Abstractions.Documentation;
using Abstractions.Documentation.Content;
using Abstractions.Documentation.Navigation;

using Example.Documentation;

using Microsoft.VisualStudio.TestTools.UnitTesting;

namespace Tests.Example.Documentation;

[TestClass]
public sealed class DocumentationTests
{
    private static readonly string PagesFolder = Repository.PathOf("docs");

    // the roots of the navigation, as the library's project file names them (DocumentationNavigationRoots)
    private static readonly string[] NavigationRoots = ["guide"];

    private static Dictionary<string, string> AllPages()
        => Directory.EnumerateFiles(PagesFolder, "*.md", SearchOption.AllDirectories)
            .ToDictionary(f => Path.GetRelativePath(PagesFolder, f).Replace('\\', '/'), File.ReadAllText);

    // a Debug build of the library writes the navigation; on a build server, this test is what notices a page that was not built
    [TestMethod]
    public void Pages_Navigation_IsUpToDate()
    {
        var pages = AllPages();

        var updated = PageNavigation.Update(pages, NavigationRoots, null);

        List<string> outOfDate = [.. pages.Keys.Where(page => pages[page] != updated[page]).Order(StringComparer.Ordinal)];
        Assert.IsEmpty(outOfDate, "The navigation of these pages is out of date: build the documentation library in Debug, which writes it: " + string.Join(" | ", outOfDate));
    }

    // every package of the repository is a page of the library, which its address on the documentation site leads to
    [TestMethod]
    public void Packages_EveryPackage_IsAPageOfTheLibrary()
    {
        List<string> files = [.. ExampleDocumentation.Libraries.SelectMany(l => l.Sections).SelectMany(s => s.Files ?? []).Select(f => f.Path)];
        var packagePages = files.Where(f => f.StartsWith("packages/", StringComparison.Ordinal));

        Assert.AreSequenceEqual(Repository.Packages.Select(p => $"packages/{p}.md").Order(StringComparer.Ordinal), packagePages.Order(StringComparer.Ordinal));
        foreach (var file in files)
            Assert.IsTrue(File.Exists(Path.Combine(PagesFolder, file)), $"docs/{file} does not exist");
    }
}
```

A package without a README page of its own (as internal packages that share one README) is not a page of a section, and the library names it in
`DocumentationLibrary.Packages` instead, which a site lists in its catalog: there, the test compares the packages with the pages and with `Packages`
together (`Repository.Packages` against the pages' ids and the libraries' `Packages`), and `Packages_Each_HasItsReadme` leaves such packages out, as a
list in the test, with the reason.

A repository with agent skills of its own adds the skills' tests: the front matter's `name` is the folder's, the `description` is at most 1024 characters
with "Use when" and no `: `, and the skill is under 500 lines.
