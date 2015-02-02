## Getting Started

Kano Apps is written in Python, which makes it easy to set up and start hacking on it right away. Before you start, there are a few **dependencies** you need to install on your Pi:

```bash
sudo apt-get install python python-gi kano-toolset kano-profile kano-themes kano-updater
```

Then just clone the repository and you should be ready to go:

```bash
# Make a local copy of the code repository
git clone git@github.com:KanoComputing/kano-apps.git

# Find the executable and run it
cd kano-apps/bin
./kano-apps
```
## Code Structure

The following section is a brief **where's what** of Kano Apps. It will give you a high-level overview of the codebase.

### `from kano_apps import ...`

Most of the code is spread across modules in the `kano_apps` Python package. That corresponds to the `kano_apps/` directory in the codebase. Here's a short summary for each of the modules:

 * **kano_apps.MainWindow**
    abc abc
 * **kano_apps.AppGrid**
 * **kano_apps.UIElements**
 * **kano_apps.AppData**
 * **kano_apps.AppInstaller**
 * **kano_apps.AppManage**
 * **kano_apps.DesktopManage**
 * **kano_apps.Media**