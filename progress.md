1. Prototype: Created a prototype that detects scientific articles based on the presence of a DOI, following the approach used by existing academic browser extensions.
2. Figure detection: Implemented figure detection based on HTML structure/tagging and filtering of elements associated with headers, footers, navigation, etc.
3. Figure interaction: Added two buttons to detected figures:
   - Sonify: plays a short C-major chord as placeholder for the eventual chart sonification.
   - Interact: no functionality, serves as placeholder for the interaction panel.
4. Data recovery research: Investigated downloadable, trained models for recovering chart data into table format:
   - ChartOne: preferred because it directly returns recovered data, provides built-in confidence metric, and is relatively small.
   - ChartAssistant: relatively small model capable of chart-to-table recovery.
   - ChartRecover: potentially trainable, but training it myself outside the project's intended scope.
5. Approaches reconsidered: Investigated chart classification as a preprocessing step, but concluded that a separate classifier may be unnecessary if the selected data-recovery model already handles chart types internally.