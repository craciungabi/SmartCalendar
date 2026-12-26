## Frontend verification

Use Node.js 24 and run `npm ci` followed by `npm test -- --watch=false`. The Angular 21 test build compiles the existing Home component and its template with a test-only navbar component. FullCalendar 6 injects its own styles.

This checkout lacks the application entry point, global stylesheet, environment files, assets and several routed components. Restore the original sources before building the full application. The Home test does not cover those screens.
