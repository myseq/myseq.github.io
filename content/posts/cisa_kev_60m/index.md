---
title: "5th Anniversary (+AI)"
date: 2026-11-01T16:04:36+08:00
tags: [ "cisa", "kev", "vulnmgmt" ]
categories: [ "Posts"  ]
summary: "Quick review on CISA KEV Trends after 60 months."
series: [ "CISA_KEV" ]
series_order: 9
draft: false
---
{{< lead >}}
*The top-5 vulnerable product list in CISA KEV catalog has a minor change.*
{{< /lead >}}

We're back since we stop updating this series 2 years ago. 

## Key Takeaways

 1. Most of the updates remain the **same**. This means our vulnerability remediation focus and priorities remains no change needed. 

 1. The top-5 vulnerable product list has a minor change. Linux **Kernel** has taken over **Flash Player** as one of the vulnerable product within CISA KEV.

 1. The peak periods for CISA to release KEV remain to same 5 specific months.

## Updates

CISA KEV has come to 60 months.
And there are total of **1766** CVE been added to CISA KEV catalog.

This is based on the latest catalog version at [ **2026.10.30/1766** ]

Highlights:

 - **Top-5 Vendors**: remain same and holding 746 (42.83%) CVE of the total (1766). 
 - **Top-5 Products**: *changed* and holding 399 (19.20%) CVE of the total (1766).
      - Products been swapped out: **Flash Player** (replaced by **Kernel**)
 - **Top-5 Months**: remain same (*Mar, Apr, May Jun, Nov*). 

## Current State

Below are the current state based on CISA KEV catalog since 2021.


  {{< chart >}}
  type: "doughnut",
  options: {
    plugins: {
        legend: { labels: { font: { size: 14, weight: 'normal' }, color: 'white' } },
        title: { display: true, color: 'white', font: { size: 18, weight: 'bold' }, text: 'Top 5 Vendors' }
    }
  },
  data: {
    labels: ['Microsoft', 'Cisco', 'Apple', 'Adobe', 'Google', 'others'],
    datasets: [{
        label: 'count',
        data: [390, 102, 95, 83, 76, 1020],
        backgroundColor: [ '#FF638477', '#FF829d77', '#FFa1b577', '#FFc1ce77', '#FFe1ee77', '#3399CC99' ],
        borderColor: [ '#FF6384', '#FF6384', '#FF6384', '#FF6384', '#FF6384', '#3399CC' ],
        borderWidth: 1,
        hoverOffset: 5
    }]
  }

  {{< /chart >}}


|Microsoft|Cisco|Apple|Adobe|Google|others|
| :-: | :-: | :-: | :-: | :-: | :-: |
|390|102|95|83|76|1020|

---


  {{< chart >}}
  type: "doughnut",
  options: {
    plugins: {
        legend: { labels: { font: { size: 14, weight: 'normal' }, color: 'white' } },
        title: { display: true, color: 'white', font: { size: 18, weight: 'bold' }, text: 'Top 5 Products' }
    }
  },
  data: {
    labels: ['Windows', 'Multiple Products (Apple)', 'Chromium V8', 'Internet Explorer', 'Kernel', 'others'],
    datasets: [{
        label: 'count',
        data: [173, 54, 41, 36, 35, 1427],
        backgroundColor: [ '#FF638477', '#FF829d77', '#FFa1b577', '#FFc1ce77', '#FFe1ee77', '#3399CC99' ],
        borderColor: [ '#FF6384', '#FF6384', '#FF6384', '#FF6384', '#FF6384', '#3399CC' ],
        borderWidth: 1,
        hoverOffset: 5
    }]
  }

  {{< /chart >}}


|Windows|Multiple Products (Apple)|Chromium V8|Internet Explorer|Kernel|others|
| :-: | :-: | :-: | :-: | :-: | :-: |
|173|54|41|36|35|1427|

---


  {{< chart >}}
  type: "scatter",
  data: {
    labels: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'],
    datasets: [ {
      type: "bar",
      label: '2026.10.30 (1766)',
      data: [53, 77, 196, 205, 294, 221, 112, 100, 135, 121, 171, 81],
      backgroundColor: ['#36A2EB33', '#36A2EB33', '#FF638433', '#FF638433', '#FF638433', '#FF638433', '#36A2EB33', '#36A2EB33', '#36A2EB33',
'#36A2EB33', '#FF638433', '#36A2EB33'],
      borderColor: ['#36A2EB', '#36A2EB', '#FF6384', '#FF6384', '#FF6384', '#FF6384', '#36A2EB', '#36A2EB', '#36A2EB', '#36A2EB', '#FF6384',
'#36A2EB'],
      borderWidth: 1
  }, {
      label: 'Mean:',
      data: [147.16666666666666, 147.16666666666666, 147.16666666666666, 147.16666666666666, 147.16666666666666, 147.16666666666666,
147.16666666666666, 147.16666666666666, 147.16666666666666, 147.16666666666666, 147.16666666666666, 147.16666666666666],
      borderWidth: 1,
      pointRadius: 0,
      type: "line"
    }]
  },

  options: {
    plugins: {
      legend: { display: false },
      title: { display: true, color: 'white', font: { size: 18, weight: 'bold' }, text: 'Distribution of KEV (by_month) vs mean = 147.16666666666666' }
    }
  }

  {{< /chart >}}


`mean_val=147.16666666666666`

|Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|53|77|196|205|294|221|112|100|135|121|171|81|

*This is the distribution of KEV added for 60 months.*



