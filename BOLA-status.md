A number of performance issues were resolved by
https://github.com/Dash-Industry-Forum/dash.js/pull/1191

### Issue Tracker
1. https://github.com/Dash-Industry-Forum/dash.js/issues/1152
2. https://github.com/Dash-Industry-Forum/dash.js/issues/1204

### Other Known Issues
* Needs fix to work well in multiperiod.
* Does not yet consider downloading at a lower quality for quicker seeking.
* Assumes buffer target is 12s &mdash; this is the case in vanilla dash.js but might be different in other projects.
* Abandonment is not active during startup (first few fragments).