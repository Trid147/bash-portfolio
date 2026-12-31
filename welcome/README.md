# Terminal Greeting & Weather Dashboard

A simple Bash script that greets the user, displays the current date and system uptime, and fetches the live weather forecast for a specified city using the OpenWeatherMap API.

## Prerequisites

- A Unix-like operating system (Linux, macOS)
- `bash` and `uptime` (pre-installed on most Linux distributions)
- `curl` (for making HTTP requests)
- `jq` (for parsing JSON responses) — install via `sudo apt install jq` or `brew install jq`
- A free API key from [OpenWeatherMap](https://openweathermap.org)

## Configuration

Open the script in any text editor and update the following variables at the top of the file:

```bash
CITY="Archangelsk"
COUNTRY="RU"
API_KEY=""
```

*Note: Use standard ISO country code.*

## Usage

1. Save the script to a file.
2. Make the script executable:
   ```bash
   chmod +x welcome
   ```
3. Run the script:
   ```bash
   ./welcome
   ```

*(Optional)* Add the script's path to the end of your `~/.bashrc` or `~/.zshrc` file to run it automatically every time you open a new terminal session.

## Example Output

```text
Hello, Trid!
Today is: Thu Dec 31 14:37:00 MSK 2026
System work time:
up 3 hours, 15 minutes
Weather in Archangelsk:
light snow
Temperature: -8.4°C
```
