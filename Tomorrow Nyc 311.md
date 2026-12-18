<!--
title: "How I Got New York Right by Getting Brooklyn Wrong"
date: 2026-12-18
author: Piotr Porzuczek
description: "My NYC Tomorrow forecast missed the city total by eight requests. Fixing its biggest mistake would have pushed the error to 113."
tags: [NYC, OpenData, Forecasting, MachineLearning, CatBoost]
-->

## My forecast for New York City was off by eight requests. Out of 11,212.

As a developer, I know exactly what to do with a result like that. Take a screenshot and crop it just above the button that says “Full results.”

Unfortunately, I put the button there.

I built [NYC Tomorrow](https://sandra388-30388.wykr.es/nyc-311-daily-outlook/) to answer questions like “How many times will people in Queens report a blocked driveway tomorrow?” Every morning the project pulls the latest NYC311 records from NYC Open Data and uses them to forecast the following day’s service requests by borough and category.

I’m quite fond of the word “report” in that question. Say somebody parks across your driveway at two in the morning. You’re asleep. At eight you walk out with a coffee in one hand and your car keys in the other. You give the guy five minutes, mostly because you’ve convinced yourself he’s in the deli. At 8:05 you file a request. That’s the timestamp I get.

The car hasn’t moved an inch in six hours. Your willingness to involve the City of New York has changed considerably.

There’s a particularly annoying question you can ask a developer who’s about to spend a weekend training a model to predict Friday’s requests. “Have you tried averaging the last four Fridays?”

I have.

Across the 42 days used to select the model for this forecast, the weekday average came in at a mean absolute error of 38.49 requests per borough and category. CatBoost learned a correction to that very same average and brought the error down to 37.65. To get the job, it had to beat the best baseline by at least 2%. It managed 2.2%.

Anyway, about that screenshot.

At 11 a.m. on Thursday, December 10, NYC Tomorrow published a forecast of 11,204 requests for Friday. Once the city records had passed the completeness and stability checks, the count for [December 11](https://sandra388-30388.wykr.es/nyc-311-daily-outlook/forecast/2026-12-11) was 11,212.

Open the full results and look at illegal parking in Brooklyn. I had 690. Brooklyn had 811.

So let’s give the model a fairly substantial upgrade. Omniscience. Due to budget constraints, it only works for illegal parking in Brooklyn.

Change 690 to 811 and leave everything else alone. The new forecast for New York is 11,325. I’ve just fixed the biggest mistake in the entire table and my citywide error has gone from 8 to 113.

Across the 42 rows in Friday’s original forecast, the overestimates added up to 388 requests and the underestimates to 396. Depending on where you put `ABS` in your SQL query, you get two very different accounts of how my Friday went.

`ABS(SUM(error))` gives me 8.

`SUM(ABS(error))` gives me 784.

If I pay a cent to process each request, my estimate for Friday’s bill is off by eight cents. Over in Queens, complaints about heat and hot water came in 52 below forecast. I doubt that freed up much time for whoever had to deal with the extra 121 parking complaints in Brooklyn.

I think I’ll try this again the next time somebody asks me to put a single number on a dashboard.

Take the worst prediction in the table, replace it with the truth and see if anyone asks you to roll back the deployment.
