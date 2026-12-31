# Downloads Sorter

A lightweight Bash script that automatically organizes your `Downloads` folder by moving common file types into their respective home directories (`Pictures`, `Music`, `Videos`, and `Documents`).

## Prerequisites

- A Unix-like operating system (Linux, macOS)
- `bash` and standard core utilities (`mv`, `cd`)

## Sorting Rules

The script scans `~/Downloads` and moves files based on their extensions:

| File Extensions | Destination Folder |
| :--- | :--- |
| `.png`, `.jpg`, `.gif` | `~/Pictures` |
| `.mp3`, `.wav` | `~/Music` |
| `.mp4`, `.mkv`, `.avi` | `~/Videos` |
| `.pdf`, `.docx`, `.txt` | `~/Documents` |

## Usage

1. Save the script to a file.
2. Make the script executable:
   ```bash
   chmod +x downloads-organizer
   ```
3. Run the script:
   ```bash
   ./downloads-organizer
   ```

*(Optional)* Move the script to `/usr/local/bin/` to run it from anywhere simply by typing `downloads-organizer`.

## Example Output

```text
Downloads folder sorted successfully.
```

## Automation

You can schedule this script to run automatically using `cron`. For example, to clean up your downloads folder every day at 8:00 PM, add the following line to your crontab (`crontab -e`):

```cron
0 20 * * * /path/to/downloads-organizer
```
