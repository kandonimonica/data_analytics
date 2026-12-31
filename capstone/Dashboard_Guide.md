# Build Your Superstore Dashboard: A Beginner's Guide

**Time needed:** about 60 to 90 minutes the first time. **Cost:** free. **You need:** a Google account and the file `superstore_dashboard_data.csv`.

> **Looker Studio is now called Data Studio.** Google changed the name in April 2026. It is the same tool, so if your class notes say "Looker Studio," they mean this one. The address is now **https://datastudio.google.com**.

## What you will build

![Dashboard layout with numbered parts](dashboard_layout.png)

| Number | Part | What it shows |
|---|---|---|
| 1 | Four filters | Let the viewer choose dates, region, segment and category |
| 2 | Four scorecards | The headline numbers |
| 3 | Column chart | Total profit by discount |
| 4 | Bar chart | Total profit by sub-category |
| 5 | Column chart | Profit margin by region |
| 6 | Column chart | Total sales by year |
| 7 | Column chart | Average profit per customer, by group |

The most important information goes at the top left, because people usually read a screen from the top down and from left to right.

## Five words to know

| Word | Meaning |
|---|---|
| **Data source** | The connection between your file and your dashboard |
| **Report** | Data Studio's name for a dashboard |
| **Dimension** | A category you group by, such as `region`. Usually shown in **green**. |
| **Metric** | A number you measure, such as `sales`. Usually shown in **blue**. |
| **Control** | A filter that the viewer can click |

**Tip:** Data Studio saves your work automatically. If something goes wrong, press **Ctrl + Z** (Windows) or **Command + Z** (Mac) to undo.

*Google updates its menus from time to time. If a button has a slightly different name, look for the closest match.*

---

## Part 1: Upload the data

1. Go to **https://datastudio.google.com** and sign in. If this is your first time, answer the short setup questions.
2. Click **Create**, then **Data source**.
3. Choose the **CSV file upload** connector (it may be called **File Upload**).
4. Click **Add data set**, then select `superstore_dashboard_data.csv`. You can also drag the file onto the page.
5. Wait for the upload to finish, then click **Connect**.

> **Upload the file only once.** Data Studio *adds* each new upload to the same data set, so a second copy would double all of your totals.

## Part 2: Check the field types

You now see a list of the columns. Click the type next to a field to change it. Check these:

| Field | Type it should be |
|---|---|
| `order_date` | Date |
| `order_year` | **Text** (it will probably say Number, so change it) |
| `sales`, `profit` | Currency > USD |
| `lost_money`, `discount_percent` | Number |
| Everything else | Text |

**Why change the year to text?** We use it as a label. We would never add 2014 and 2015 together.

## Part 3: Create three calculated fields

A **calculated field** is a formula, like one in a spreadsheet. For each row in the table:
1. Click **Add a field**, then **Add calculated field**.
2. Type the name and the formula, then click **Save**.
3. Return to the list of fields and set the type.

| Name | Formula | Type |
|---|---|---|
| `Profit Margin` | `SUM(profit) / SUM(sales)` | Percent |
| `Loss Rate` | `SUM(lost_money) / COUNT(order_id)` | Percent |
| `Profit per Customer` | `SUM(profit) / COUNT_DISTINCT(customer_code)` | Currency > USD |

**What is Loss Rate?** The share of order lines that lost money. The `lost_money` column is 1 for a loss and 0 for everything else, so adding it up counts the losses.

When all three are done, click **Create report**, then confirm that you want to add the data.

## Part 4: Set up the page

1. If Data Studio added a table for you, click it and press **Delete**.
2. Click **Untitled Report** at the top left and name it `Superstore Profit Dashboard`.
3. Click an empty part of the page. In the panel on the right, find the canvas size and make the page taller, about **1200 wide by 900 high**.
4. Click the **Text** tool, draw a box across the top, and type: **Superstore Profit Dashboard, 2014-2017**
5. Add a smaller text box below it: *Key takeaway (all data): order lines discounted by more than 20% lost $135,376 in total.*

## Part 5: Add the four scorecards (number 2 in the picture)

1. Click **Add a chart**, choose **Scorecard**, and click on the page.
2. In the **Setup** tab on the right, set the **Metric** to `sales`.
3. Copy the scorecard (**Ctrl/Command + C**, then **V**) three times.
4. Change the metrics of the copies to `profit`, `Profit Margin` and `Loss Rate`.
5. To rename the first two, click the pencil or type icon next to the metric and enter `Total Sales` and `Total Profit`.

### ✅ Stop and check
| Scorecard | Should show |
|---|---|
| Total Sales | **$2,297,201** |
| Total Profit | **$286,397** |
| Profit Margin | **12.5%** (12.47%) |
| Loss Rate | **18.7%** (18.72%) |

Your version may shorten large numbers, such as $2.3M. If the numbers don't match, see **Troubleshooting** before you go on.

## Part 6: Add the charts

**For every chart:** click **Add a chart**, choose the type, click on the page, then use the **Setup** tab for the data and the **Style** tab for the look. In **Style**, turn on **Show data labels** and **Show title**, and type the title from the table below.

| # | Chart type | Dimension | Metric | Sort by | Title |
|---|---|---|---|---|---|
| 3 | Column chart | `discount_band` | `profit` | `discount_band`, ascending | Total profit by discount |
| 4 | Bar chart | `sub_category` | `profit` | `profit`, ascending | Total profit by sub-category |
| 5 | Column chart | `region` | `Profit Margin` | `Profit Margin`, ascending | Profit margin by region |
| 6 | Column chart | `order_year` | `sales` | `order_year`, ascending | Total sales by year |
| 7 | Column chart | `customer_group` | `Profit per Customer` | `Profit per Customer`, descending | Average profit per customer, by group |

**Important for chart 4:** there are 17 sub-categories, but Data Studio may show only 10 bars. In the **Setup** tab, find **Number of bars** and set it to **17**. Make this chart tall enough for all of the names.

**Shortcut:** make one column chart, then copy and paste it and change its settings.

> **Why are the titles so plain?** On a slide, a title like "Central has the lowest margin" is stronger. On a dashboard, a filter could make that sentence wrong, so neutral titles are safer.

## Part 7: Add the filters (number 1 in the picture)

**Drop-down filters**
1. Click **Add a control**, then **Drop-down list**, and place it below the title.
2. In the **Setup** tab, set the **Control field** to `region`.
3. Copy it twice, and change the copies to `segment` and `category`.

**Date filter**
1. Click **Add a control**, then **Date range control**.
2. In the **Setup** tab, set the default date range to **Custom** or **Fixed**.
3. Choose **January 1, 2014** to **December 31, 2017**.

## Part 8: Test it

Click **View** at the top right to see the dashboard as your audience will. Try one filter at a time, and clear it before trying the next.

| Filter | Total Sales | Total Profit | Profit Margin | Loss Rate |
|---|---|---|---|---|
| None | $2,297,201 | $286,397 | 12.5% | 18.7% |
| Region = Central | $501,240 | $39,706 | 7.9% | 31.9% |
| Category = Furniture | $742,000 | $18,451 | 2.5% | 33.7% |
| Dates = 2017 only | $733,215 | $93,439 | 12.7% | 18.7% |

If all four rows match, your dashboard works.

## Part 9: Make it look good

- Line up the edges: select several items (hold **Shift** and click), then use **Arrange > Align**.
- Use one main color for all of the charts.
- Leave some empty space between items.
- Add a small text box at the bottom: *Source: Tableau Sample - Superstore, via Kaggle (vivek468). Fictitious company, for education only. Loss Rate = share of order lines with negative profit.*

## Part 10: Share it and add it to your README

1. Click **Share**.
2. Find the link settings and choose **Anyone with the link can view**. Do **not** choose "can edit."
3. Copy the link, then open it in a **private or incognito window** to make sure that it works without signing in.
4. In `README.md`, replace the line `- [ ] BI dashboard link` with this, using your own link:

```markdown
- [x] [BI dashboard link](PASTE_YOUR_LINK_HERE)
```

5. Take a screenshot of the finished dashboard for your slides, in case the internet is slow on presentation day.

> **School or work account?** Some organizations block public links. If you don't see that option, use a personal Google account.

---

## Troubleshooting

| Problem | Try this |
|---|---|
| Totals are double | The file was uploaded twice. Edit the data source and remove the extra file. |
| "No data" or totals too low | Check that the date filter covers 2014 to 2017, and clear the other filters. |
| Year chart shows one bar or strange numbers | Set `order_year` to **Text** in the data source. |
| Margin shows 0.12 instead of 12% | Set the type of `Profit Margin` to **Percent**. |
| Chart 4 is missing sub-categories | Set **Number of bars** to 17. |
| Discount bars are in the wrong order | Sort by `discount_band`, ascending. The numbers in the labels keep them in order. |
| A chart says "Invalid metric" or shows an error | Re-check the spelling of the formula in Part 3. |

## Presenting your dashboard (about 1 minute)

1. **Start with the headline numbers:** "Superstore keeps 12.5 cents of every sales dollar."
2. **Point to chart 3:** "Discounts above 20% lose money."
3. **Use one filter:** choose **Central** and say, "Watch the margin fall to 7.9%."
4. **Finish with the action:** "That is why I recommend reviewing discounts above 20%."

---

## About the data file

`superstore_dashboard_data.csv` has **9,994 rows** (one per order line) and **15 columns**.

| Column | Meaning |
|---|---|
| `order_id` | Order number. One order can have several rows. |
| `order_date` | Date of the order |
| `order_year` | Year of the order |
| `region`, `state` | Where the order was shipped |
| `segment` | Consumer, Corporate or Home Office |
| `customer_code` | A made-up code for each customer |
| `customer_group` | The group from our clustering: Big spenders, Steady regulars or Discount-heavy |
| `category`, `sub_category` | Type of product |
| `discount_percent` | Discount given, so 20 means 20% off |
| `discount_band` | Discount in four groups, numbered so that they sort correctly |
| `sales`, `profit` | US dollars |
| `lost_money` | 1 if the order line lost money, 0 if not |

**What we changed from the original file**
- **Privacy:** we removed customer names. We also replaced the customer IDs, because the originals contain each customer's initials.
- **Kept only the columns we need,** and gave them simple names that Data Studio accepts.
- **Added** the year, discount band, loss flag and customer group.
- **Kept every row.** The totals match the notebook.

**Two things to remember**
- **Customer groups are fixed.** They were calculated from all four years, so they don't change when you use a filter.
- **Don't put this CSV in a public GitHub repository.** Tableau does not publish an open license for this data. Share the dashboard and link to the [Kaggle page](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) instead.

## Google's help pages
- [Upload CSV files](https://docs.cloud.google.com/data-studio/upload-csv-files)
- [Create a report](https://docs.cloud.google.com/data-studio/tutorial-create-a-new-report)
- [Calculated fields](https://docs.cloud.google.com/data-studio/add-edit-and-troubleshoot-calculated-fields)
- [Bar and column charts](https://docs.cloud.google.com/data-studio/bar-chart-and-column-chart-reference)
- [Controls](https://docs.cloud.google.com/data-studio/about-controls)
- [Share a report](https://docs.cloud.google.com/data-studio/invite-others-to-your-reports)
