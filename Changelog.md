#4.2
The Generalisation and Regression-Sweep Update
- Laid the groundwork for supporting content other than Chatango rooms by creating more universal infrastructure/separating the code for chatango rooms from the core content-box infrastructure
  - This also includes a new formula for inputting addresses, etc into content-box input feilds (still attempts to guess if no override is supplied). See [advanced content input instructions](//github.com/MarcosCosmos/Portal/wiki/Usage#advanced-input) for more details
- Re-arrangement of the settings portion of the config, e.g. viewMode renamed to defaultViewMode, added a fallbackContentType for when heuristic resolution fails
- Added an Iframe content manager, which the app now defaults to (the ch-loader still defaults to chatango-room)
- Modified the way header content/pages are managed again. Additional coupling has been created, but it's neater
- Fixed *a lot* of regressions, etc
#4.1
- Fixed the ch-loader
- Implemented minimal view
- Fixed minor CSS bugs
#4.0
- Switched from a monolithic file to a distribution of files compiled with webpack.