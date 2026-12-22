# Meta

## How to reference other objects in markdown

### My Cool Section

[Jump to that section](#my-cool-section)

<a id="my-spot"></a>
This is the line I want to link to.

[Go to that line](#my-spot)

# Table of Contents

## [Editor](#editor)

## [Utils](#utils)

### [Force game crash](#force-game-crash)

# Contents

## Editor

## Utils

### Force game crash

```c#
public class CrashTester : MonoBehaviour
{
    public void Crash()
    {
        Utils.ForceCrash(ForcedCrashCategory.AccessViolation);
    }
}
```
