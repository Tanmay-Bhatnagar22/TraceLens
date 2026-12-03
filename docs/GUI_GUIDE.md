# GUI Guide

TraceLens provides a tabbed Tkinter desktop application launched via `python src/main.py` or `TraceLens.exe` (Windows GUI build).

---

## Application Overview

The main window organizes extraction, editing, history search, risk analysis, and report preview into five dedicated tabs with a unified menu bar and status bar.

![Main Application Window](../Screenshots/image.png)

---

## Application Tabs

### 1. Extractor Tab
Browse and select a file to parse metadata properties and automatically index the record into SQLite (`file_metadata.db`).

![Extractor Tab](../Screenshots/gui_extractor_tab.png)

### 2. Editor Tab
View and edit parsed metadata attributes. Immutable system headers (`File Name`, `File Size`, `File Type`, `Extracted At`, `Modified On`) are preserved.
- **Save Changes:** Updates the stored metadata JSON in SQLite.
- **Write Back to File:** Commits changes to the physical file on disk (or creates a `.meta.json` sidecar for unsupported binary formats).

![Editor Tab](../Screenshots/gui_editor_tab.png)

### 3. Risk Analyzer Tab
Displays the `0–100` heuristic privacy risk score, risk tier (`LOW`, `MEDIUM`, `HIGH`), triggered `rules.yaml` rules, remediation advice, chronological event timeline, and forensic anomaly warnings.

![Risk Analyzer Tab](../Screenshots/gui_risk_analyzer_tab.png)

### 4. Preview & Reports Tab
Previews generated PDF reports directly in the UI and exports reports to PDF, TXT, JSON, XML, CSV, or Excel.
- **Zoom Controls:** Zoom in, zoom out, and reset zoom on rendered PDF pages.
- **Requirement:** Live PDF page rendering uses `pdf2image` and requires **Poppler** on `PATH`. Without Poppler, PDF export still works while preview falls back to text.

![Preview and Reports Tab](../Screenshots/gui_preview_reports_tab.png)

### 5. History Tab
Search, filter (by file type or date range), sort, inspect, and bulk-export historical records stored in SQLite.

![History Tab](../Screenshots/gui_history_tab.png)

---

## Dialogs & Analytics

### Batch Processing Dialog (**Tools → Batch Process**)
Recursively or non-recursively scans directories in a background worker thread with live progress, per-file status, format filtering, and CSV/JSON result export.

![Batch Processing Dialog](../Screenshots/gui_batch_processing.png)

### Statistics Dashboard (**Tools → Statistics Dashboard**)
Interactive Matplotlib dashboard displaying summary KPIs, risk distribution charts, file format breakdowns, file size histograms, and extraction timelines.

![Statistics Dashboard KPIs](../Screenshots/gui_analytics_dashboard_kpi.png)

![Statistics Dashboard Visual Charts](../Screenshots/gui_analytics_dashboard_chart.png)

---

## Menu Bar Reference

- **File:** New Project (`Ctrl+N`), Open File (`Ctrl+O`), Import Metadata, Export Results (`Ctrl+E`), Recent Files, Exit (`Alt+F4`)
- **Edit:** Clear All Data, Copy Results (`Ctrl+C`)
- **View:** Refresh All Data (`F5`), Zoom In (`Ctrl++`), Zoom Out (`Ctrl+-`), Reset Zoom (`Ctrl+0`), Full Screen (`F11`)
- **Tools:** Generate Report, Batch Process, Backup Database, Clear History, Statistics Dashboard
- **Help:** Documentation (`F1`), Getting Started, Keyboard Shortcuts (`Ctrl+?`), View Application Logs, Check for Updates, About TraceLens, Credits, Report an Issue, Contact Support

> [!NOTE]
> In v2.0.0, **Tools → Backup Database** copies `"metadata.db"` from the current working directory rather than the default `%LOCALAPPDATA%\TraceLens\file_metadata.db` path. To back up the default database directly, copy `%LOCALAPPDATA%\TraceLens\file_metadata.db` (Windows) or `~/.local/share/TraceLens/file_metadata.db` (Linux/macOS).
