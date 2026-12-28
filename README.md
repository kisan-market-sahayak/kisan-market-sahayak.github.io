# Kisan Market Sahayak

A simple phone website that helps farmers compare mandis. It shows the **money in hand** after commission, transport, loading and weighing. It works in Marathi, Hindi and English.

## Change the prices

Open `data/prices.csv`, press the pencil button, add one line and press **Commit changes**. Example:

```
2026-12-28,Soybean,Nagpur,7100,7400,7300,agmarknet.gov.in
```

The order is: date, crop, market, low, high, common price, source. The website shows the new price in a few minutes.

## Change the costs

| File | What is in it |
|---|---|
| `data/mandis.csv` | Commission, loading and weighing for each mandi |
| `data/villages.csv` | Villages, and the distance from each village to each mandi. Farmers cannot change these |
| `data/settings.csv` | Transport rate per quintal per km |
| `data/crops.csv` | Crop names in three languages |

When you have real costs, change "Costs are samples" to `No` in `data/settings.csv`.

## Please note

- The costs are samples until real rates are collected.
- The AI price forecast is not ready. It needs 3 to 5 years of prices and a proper test.
- The website gives an estimate, not a promise. The farmer makes the final choice.
