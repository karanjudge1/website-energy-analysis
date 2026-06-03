# Exploring Energy Use of Corporate and University Websites

## Project Overview

This repository presents the results and findings from a project investigating the estimated energy use of selected corporate and university websites.

The project used browser-based testing and data analysis to compare website load time, CPU power, and estimated energy use. The purpose of this repository is to make the results easy to view, navigate, and reuse.

## Testing Method

The project used Chrome DevTools browser-based testing and a cleaned dataset to compare websites under consistent testing conditions.

Main metrics analysed:

- Load time in seconds
- Average CPU power in watts
- Estimated energy use in joules
- Website category comparison
- Time-of-day comparison

## Overall Results

![Overall comparison](graphs/overall-comparison.png)

## University vs Corporate Average

![Category comparison](graphs/category-comparison.png)

## Website Results

### University Websites

| Website | Results Page |
|---|---|
| AUT | [View results](websites/aut.md) |
| Lincoln University | [View results](websites/lincoln-university.md) |
| University of Auckland | [View results](websites/university-of-auckland.md) |
| University of Canterbury | [View results](websites/university-of-canterbury.md) |
| University of Massey | [View results](websites/university-of-massey.md) |
| University of Otago | [View results](websites/university-of-otago.md) |
| University of Waikato | [View results](websites/university-of-waikato.md) |
| Victoria University of Wellington | [View results](websites/victoria-university-of-wellington.md) |

### Corporate Websites

| Website | Results Page |
|---|---|
| Air New Zealand | [View results](websites/air-new-zealand.md) |
| Auckland International Airport | [View results](websites/auckland-international-airport.md) |
| Countdown (Woolworths NZ) | [View results](websites/countdown-woolworths-nz.md) |
| Fisher & Paykel Healthcare | [View results](websites/fisher-and-paykel-healthcare.md) |
| Fonterra | [View results](websites/fonterra.md) |
| Meridian Energy | [View results](websites/meridian-energy.md) |
| Spark New Zealand | [View results](websites/spark-new-zealand.md) |
| Xero | [View results](websites/xero.md) |

## Summary Pages

- [University website summary](results/university-summary.md)
- [Corporate website summary](results/corporate-summary.md)
- [Combined website comparison](results/combined-comparison.md)

## Dataset

The cleaned dataset is available in the `data` folder:

- `cleaned-data.csv`
- `Cleaned Data Collection.xlsx`

## Key Findings

- University websites had a higher average estimated energy use than corporate websites in this dataset.
- Website energy results varied noticeably between individual websites.
- Sites with longer load times and higher CPU power generally showed higher estimated energy use.
- Results should be treated as comparative estimates, not exact whole-system energy measurements.

## Limitations

This project uses browser-side and estimated energy-related metrics. It does not measure complete data-centre energy use, internet infrastructure energy, or full lifecycle carbon emissions. Results are best used for comparison between tested websites under the selected method.

## Future Work

Future work could include:

- Testing more websites
- Using external watt meters for validation
- Automating the testing process
- Testing across different devices and browsers
- Adding data transfer/page weight metrics if available
