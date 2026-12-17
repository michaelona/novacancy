# NoVacancy: Campus Availability Forecaster for UNC Charlotte
![Project Logo](media/screenshots/bannerV2.png)


## Features
- **Live Parking Availability** – View near real-time occupancy updates for campus parking decks.
- **UREC Support** - Get a preview of how busy the gym will be at various times during the week.
- **Onyx Forecasting Engine** – Custom-built machine learning models forecast parking availability up to 48 hours into the future.
- **Historical Calendar** – Browse historical parking conditions for any day to view trends, special events, holidays, and weather impacts.
- **Native iOS app** - NoVacancy on iOS provides an intuitive and modern app experience. Designed from the ground up to be glanceable, power efficient, and personalized to each user.


## Meet Onyx
Onyx is the name for the predictive intelligence behind NoVacancy. This custom-built machine learning model predicts availability using historical occupancy, weather, school academic and athletic calendars, and more. 
- Extensively tested using walk-forward historical backtesting to evaluate performance across thousands of real-world forecasts.
- Typical forecast error lands approximately within **6 percentage points**. It learns continuously as new parking data becomes available.

*A live Forecast Accuracy Report is planned for a future release so users can view real-world model performance directly in the app.*

---

### Tech Stack

- **Languages:** Python, Swift, SQL
- **Frameworks:** SwiftUI, Flask, Gunicorn
- **Machine Learning:** scikit-learn, pandas
- **Database:** PostgreSQL
- **Cloud:** Google Cloud Platform, Docker
- **Authentication:** Firebase Authentication


## Get NoVacancy
NoVacancy Campus is available now on the [App Store](https://apps.apple.com/us/app/novacancy-campus/id6793805724)

---
> [!IMPORTANT]
> The core source code is maintained in a private repository. Public snippets of code that enable this project are available in the [snippets](/snippets) folder.


---

## License

**All Rights Reserved.**

Copyright © 2026 Michael Onate

This project contains proprietary software developed by the author. The source code, forecasting pipeline, and other original content is private and may not be copied or used to create derivative works without prior written permission.

Parking occupancy data and other third-party materials remain the property of their respective owners and are used subject to applicable permissions and terms.

</file>
