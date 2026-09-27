# ADOFAI (internal)

> This document describes the `ADOFAI` class.

## Overview

The `ADOFAI` class exposes direct references to the game's own internal objects (`scrController`, `scrConductor`, `scrLevelMaker`, the chosen/red/blue planets, level data, etc.) for use by other parts of Overlayer's code, and by [JavaScript modules](Home#javascript-module-support).

> [!NOTE]
> None of the members in this class are currently registered as `{Tag}` placeholders — they exist for internal and scripting use, not for direct use in overlay text.
