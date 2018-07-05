1. Build the bundle inside the Ansyn project, like:
```bash
ANSYN_ROOT=~/Desktop/Development/Columbus/ansyn/build/buildBundle
cd $ANSYN_ROOT

gulp createCdn
```

2. Import the bundle script in index.html
```html
<script type="text/javascript" src="scripts/ansynNoZone.js"></script>
```
Explanation: When using the Ansyn component from Angular 1, we need to not include zone.js in Ansyn, because it is already included in Angular 1.

3. Copy Ansyn's assets (images, fonts, etc). See the `build.sh` script, which does a full component build https://github.com/AnSyn/ansyn-angular1/blob/master/build.sh

4. In the code, create an `AsnynBuilder` object. See https://github.com/AnSyn/ansyn-angular1/blob/master/app/view1/view1.js#L16.

5. The component functionality is exposed via the API object.