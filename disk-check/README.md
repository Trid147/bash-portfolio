# Disk Usage Monitor

A lightweight Bash script that checks the current disk usage of the root partition (`/`) and outputs a warning if it reaches or exceeds 90%.

## Prerequisites

- A Unix-like operating system (Linux, macOS)
- `bash`, `df`, and `awk` (pre-installed on most systems)

## Usage

1. Save the script to a file.
2. Make the script executable:
   ```bash
   chmod +x disk-check
   ```
3. Run the script:
   ```bash
   ./disk-check
   ```

## Example Output

**When usage is below 90%:**
```text
The disk is not full. 45% of the disk space is in use.
```

**When usage is 90% or higher:**
```text
Warning! The disk is full! 92% of the disk space is in use!
```

## Customization

To change the alert threshold, modify the number `90` in the `if` condition inside the script:

```bash
if [ "\$USAGE_NUMBER" -ge 90 ]; then
```

## Automation

You can schedule this script to run automatically using `cron`. For example, to run it every hour, add the following line to your crontab (`crontab -e`):

```cron
0 * * * * /path/to/disk-check
```
