# Finding gaps in the market for coffee shops near London Underground stations

Simon Cottrell

17 March 2021

## Introduction

### Background
The London Underground (informally known as the "tube") is a very heavily used local rail system in London, the capital city of the United Kingdom.  In normal times (outside of the COVID-19 pandemic), tens of thousands of people pass through a typical central London tube station each day, and it can be observed that there is a high demand for light food and drink establishments, such as coffee shops, from station users.  This report aims to help a business looking to set up a coffee shop in central London to identify where there may be a gap in the market.

### Problem
Obviously the number of existing coffee shops in the vicinity of a station is one factor in predicting where there may be a gap in the market.  However, the size of the potential market is determined by the number of people passing through the area.  As a proxy for this, we will make use of station usage data.  We will identify stations that have a low density of coffee shops nearby, in relation to the number of station users.  We will then geographically cluster such stations, to see if there are any particular parts of the city where they occur.
