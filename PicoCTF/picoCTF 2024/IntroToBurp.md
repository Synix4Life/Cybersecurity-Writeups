# 'GET aHEAD'

![Easy](https://img.shields.io/badge/Difficulty-Easy-limegreen?style=for-the-badge)

![Kind](https://img.shields.io/badge/Category-Web_Exploitation-lightblue?style=for-the-badge)

![Rating](https://img.shields.io/badge/My_Rating-2/5-aqua?style=for-the-badge)

## Description

\_

## Files/ Setup

Launch instance

## Analysis

My first attempt was to simply interact with the website normally. I entered different credentials and tried various OTP values, including obvious guesses like admin or simple numbers, but nothing worked.

Next, I started experimenting with modifying input values. I tried changing credentials and manipulating fields, but this also didn’t lead anywhere. At this point, it became clear that the vulnerability was likely not in the credentials themselves. The title also suggested that we need BurpSuite. Therefore, I thought that I will most likely need to modify fields, not just simply HTTP methods or credentials.

This allowed me to see the exact request being sent to the server, including the OTP field. After observing the request structure, I tried modifying the OTP value, but the server still rejected it. Finally, I attempted removing the OTP field entirely from the request before forwarding it.

This worked: The server accepted the request without validating the OTP, and I was successfully authenticated, which granted me the flag.

## Solution Steps

1. Open BurpSuite
2. Make a Proxy Server and Start listening
3. Open the website in the BurpSuite- listening browser
4. Enter any Credentials
5. Capture OTP request and remove OTP field completely
6. Get authenticated

## Flag

`picoCTF{#0TP_Bypvss_SuCc3$S_c94b61ac}`

## Key Insights

An interesting challenge for getting into tools like BurpSuite, however it is challenging... In my opinion, removing the OTP field is a good idea, but you have to understand that first, which will be hard.

## Tools Used

- BurpSuite

