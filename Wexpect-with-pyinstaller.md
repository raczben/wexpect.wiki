## Intro

The legacy wexpect was compatible with [py2exe][1], but the latest version of py2exe has been released in 2014! So based on several requests (see [#12][2]) the [pyinstaller][3] support has been implemented in version [v3.3.0][4] (While the py2exe support has been removed.)

## How to use Wexpect with pyinstaller

### Version

First, be sure, that you use wexpect [v3.3.0][4] or higher.

### Use new-structured wexpect

First, the legacy-wexpect does not support pyinstaller (and it will *not* support in the future.) So switch to one fo the new-structured wexpect, by setting the `WEXPECT_SPAWN_CLASS` environment variable to `SpawnPipe`. Enter `set WEXPECT_SPAWN_CLASS=SpawnPipe` in Windows' CMD, or write`os.environ['WEXPECT_SPAWN_CLASS']='SpawnPipe'` in python before importing wexpect. After this modification, please test your code without pyinstaller, because some feature has not been implemented in `SpawnPipe`.

### Create wexpect executable

Because wexpect uses a *console-reader* subprocess to manipulate the child's console, you have to create and place this, *console-reader* or *wexpect* executable beside your application. To create *wexpect* executable download/clone wexpect from [GitHub][5]. There is a `wexpect.spec` pyinstaller spec file in the repo's folder. Start pyinstaller with this file: `pyinstaller wexpect.spec`. This will create the *console-reader* executable. The freeze of the wexpect has to run once per wexpect versions. This *console-reader* executable must be delivered with your script's executable.

### Create your executable

Finally, freeze your script with pyinstaller with `pyinstaller your_script.py`. Place wexpect's bundle beside your scrip's bundle.

```
dist
 ├─wexpect
 │  ├─ ...
 │  ├─ wexpect.exe
 │  └─ ...
 └─your_script
    ├─ ...
    ├─ your_script.exe
    └─ ...
```

[1]: https://pypi.org/project/py2exe
[2]: https://github.com/raczben/wexpect/issues/12
[3]: https://www.pyinstaller.org/
[4]: https://pypi.org/project/wexpect/3.3.0/
[5]: https://github.com/raczben/wexpect/archive/master.zip