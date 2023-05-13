## Installation

### Windows

Download `QuteScoop-...-win.zip` and unzip it.
Run `QuteScoop.exe`.

### Linux

Using the shell just because ... we can.
```
mkdir QuteScoop && cd QuteScoop
# download latest Linux release asset
curl --silent https://api.github.com/repos/qutescoop/qutescoop/releases/latest \
  | jq -r '.assets[] | select(.name | test("-linux")) .browser_download_url' \
  | xargs wget 
tar xvzf QuteScoop-*-linux.tgz --one-top-level
QuteScoop-*-linux/QuteScoop.sh
# there is a QuteScoop.desktop packaged that you can adapt and integrate.
```
### MacOS

Currently suspended. Please join the discussion [here](https://github.com/qutescoop/qutescoop/issues/48) if you are interested in Mac builds.