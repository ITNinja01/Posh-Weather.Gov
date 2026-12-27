# 🌦️ Posh-Weather.Gov

![PowerShell Gallery version](https://img.shields.io/powershellgallery/v/Posh-Weather.Gov?label=PowerShell%20Gallery)
![PowerShell 5.1+](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?logo=powershell&logoColor=white)
![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)

Get current conditions and forecasts from the **National Weather Service (Weather.gov)** in PowerShell. Choose a location using your public IP or a ZIP/postal code, then view current weather, heat index, wind chill, or a short and full forecast.

> **Coverage:** Weather.gov provides forecasts for the United States and its territories. A location lookup succeeding does not guarantee Weather.gov has coverage for that location.

## ✨ Features

- 🌡️ Current weather observations
- 🥵 Current heat index
- 🧊 Current wind chill
- 🗓️ Short forecasts with an hourly outlook
- 🔭 Full forecasts with a more detailed hourly outlook
- 📍 IP-based or ZIP/postal-code location lookup

## 📦 Install from the PowerShell Gallery

Install for the current user:

```powershell
Install-Module -Name Posh-Weather.Gov -Scope CurrentUser
Import-Module -Name Posh-Weather.Gov
```

Update to the latest Gallery release:

```powershell
Update-Module -Name Posh-Weather.Gov
```

Browse the package on the [PowerShell Gallery](https://www.powershellgallery.com/packages/Posh-Weather.Gov) or view the [source repository](https://github.com/ITNinja01/Posh-Weather.Gov).

## 🚀 Quick start

The functions are interactive and do not take parameters. IP-based commands use your public IP to estimate your location:

```powershell
Get-CurrentWeatherByIP
Get-WeatherForecastShortByIP
Get-WeatherForecastFullByIP
```

ZIP-based commands prompt for a ZIP/postal code and country:

```powershell
Get-CurrentWeatherByZip
Get-WeatherForecastShortByZip
Get-WeatherForecastFullByZip
```

For U.S. locations, enter your ZIP code and `US` (or `United States`) when prompted.

## 🧭 Commands

| Command | Location | What it displays |
| --- | --- | --- |
| `Get-CurrentWeatherByIP` | Public IP | Current conditions from the nearest observation station. |
| `Get-CurrentWeatherByZip` | ZIP/postal code | Current conditions from the nearest observation station. |
| `Get-CurrentHeatIndexByIP` | Public IP | Current heat index and observation details. |
| `Get-CurrentHeatIndexByZip` | ZIP/postal code | Current heat index and observation details. |
| `Get-CurrentWindChillByIP` | Public IP | Current wind chill and observation details. |
| `Get-CurrentWindChillByZip` | ZIP/postal code | Current wind chill and observation details. |
| `Get-WeatherForecastShortByIP` | Public IP | Upcoming forecast periods and an hourly outlook. |
| `Get-WeatherForecastShortByZip` | ZIP/postal code | Upcoming forecast periods and an hourly outlook. |
| `Get-WeatherForecastFullByIP` | Public IP | Expanded forecast periods and a longer hourly outlook. |
| `Get-WeatherForecastFullByZip` | ZIP/postal code | Expanded forecast periods and a longer hourly outlook. |

Commands display formatted results in the console.

## 🔌 Data sources and privacy

- **Weather.gov API** provides observations and forecasts.
- **IP-based commands** request location information from [ipinfo.io](https://ipinfo.io/). This sends your public IP address to that service to estimate your location.
- **ZIP-based commands** use [Zippopotam.us](https://api.zippopotam.us/) to resolve a postal code to coordinates before requesting weather data.

An internet connection is required. No API key is configured by this module.

## 🗂️ Repository layout

| Path | Purpose |
| --- | --- |
| `Posh-Weather.Gov.psd1` | Module manifest and exported command list. |
| `Posh-Weather.Gov.psm1` | Loads and exports the module functions. |
| `Functions/` | Weather lookup and forecast implementations. |
| `LICENSE` | GNU General Public License v3.0. |

## 📜 License

Released under the [GNU General Public License v3.0](./LICENSE).
