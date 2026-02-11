# LOADIND MYSQL


```python
%reload_ext sql
%sql mysql+mysqlconnector://root:7373421@localhost/
```

# CREATING DATABASE AND TABLE


```sql
%%sql
CREATE DATABASE ibm_hr_data;;
```

     * mysql+mysqlconnector://root:***@localhost/
    1 rows affected.
    




    []



# LOAD EXCEL LARGE DATA INTO SQL TABEL
- Used the Import Wizard to Create table

# Query 1: The Attrition Overview (The "High-Level" View)
- This gives HR a quick look at how many people left vs. stayed.


```sql
%%sql
SELECT 
    Attrition, 
    COUNT(*) as Employee_Count,
    ROUND(COUNT(*) * 100.0 / (SELECT COUNT(*) FROM ibm_hr_data.hr_data), 2) AS Percentage
FROM ibm_hr_data.hr_data
GROUP BY Attrition;
```

     * mysql+mysqlconnector://root:***@localhost/
    2 rows affected.
    




<table>
    <tr>
        <th>Attrition</th>
        <th>Employee_Count</th>
        <th>Percentage</th>
    </tr>
    <tr>
        <td>Yes</td>
        <td>237</td>
        <td>16.12</td>
    </tr>
    <tr>
        <td>No</td>
        <td>1233</td>
        <td>83.88</td>
    </tr>
</table>



## Observstion
- Overall Turnover: Out of 1,470 employees, 237 people have left the company.
- Attrition Rate: Our current attrition rate stands at 16.1%, which serves as our baseline metric.
- Retention Success: On the bright side, the vast majority (83.9%) of the workforce is staying.
- The Goal: We need to investigate the "Yes" group to see if this 16% is concentrated in specific roles.
- Impact: A 16% rate is significant; reducing this by just 2-3% could save the company huge recruitment costs.

# Query 2: The "Overtime" Danger Zone
- Is working overtime a primary cause of burnout?


```sql
%%sql
SELECT 
    OverTime, 
    COUNT(*) as Total_Employees,
    SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) as Leavers,
    ROUND((SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) / COUNT(*)) * 100, 2) as Attrition_Rate
FROM ibm_hr_data.hr_data
GROUP BY OverTime;
```

     * mysql+mysqlconnector://root:***@localhost/
    2 rows affected.
    




<table>
    <tr>
        <th>OverTime</th>
        <th>Total_Employees</th>
        <th>Leavers</th>
        <th>Attrition_Rate</th>
    </tr>
    <tr>
        <td>Yes</td>
        <td>416</td>
        <td>127</td>
        <td>30.53</td>
    </tr>
    <tr>
        <td>No</td>
        <td>1054</td>
        <td>110</td>
        <td>10.44</td>
    </tr>
</table>



## Observation
- The Burnout Link: Employees working overtime are leaving at a much higher rate (30.5%) compared to those who don't.
- 3x Risk: Essentially, an employee is 3 times more likely to quit if they are consistently working extra hours.
- Headcount Impact: Even though fewer people work overtime (416 total), they account for more than half of our total leavers (127 out of 237).
- Work-Life Balance: This suggests that "crunch culture" is likely the primary reason for our high turnover.
- Actionable Fix: Reducing mandatory overtime could potentially cut our overall attrition rate by a significant margin.

# Query 3: Job Role & Satisfaction Analysis
- Which roles are the unhappiest? (This helps HR target their retention efforts).


```sql
%%sql
SELECT 
    JobRole, 
    ROUND(AVG(JobSatisfaction), 2) as Avg_Satisfaction,
    ROUND(AVG(MonthlyIncome), 2) as Avg_Income,
    SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) as Total_Leavers
FROM ibm_hr_data.hr_data
GROUP BY JobRole
ORDER BY Total_Leavers DESC;
```

     * mysql+mysqlconnector://root:***@localhost/
    9 rows affected.
    




<table>
    <tr>
        <th>JobRole</th>
        <th>Avg_Satisfaction</th>
        <th>Avg_Income</th>
        <th>Total_Leavers</th>
    </tr>
    <tr>
        <td>Laboratory Technician</td>
        <td>2.69</td>
        <td>3237.17</td>
        <td>62</td>
    </tr>
    <tr>
        <td>Sales Executive</td>
        <td>2.75</td>
        <td>6924.28</td>
        <td>57</td>
    </tr>
    <tr>
        <td>Research Scientist</td>
        <td>2.77</td>
        <td>3239.97</td>
        <td>47</td>
    </tr>
    <tr>
        <td>Sales Representative</td>
        <td>2.73</td>
        <td>2626.00</td>
        <td>33</td>
    </tr>
    <tr>
        <td>Human Resources</td>
        <td>2.56</td>
        <td>4235.75</td>
        <td>12</td>
    </tr>
    <tr>
        <td>Manufacturing Director</td>
        <td>2.68</td>
        <td>7295.14</td>
        <td>10</td>
    </tr>
    <tr>
        <td>Healthcare Representative</td>
        <td>2.79</td>
        <td>7528.76</td>
        <td>9</td>
    </tr>
    <tr>
        <td>Manager</td>
        <td>2.71</td>
        <td>17181.68</td>
        <td>5</td>
    </tr>
    <tr>
        <td>Research Director</td>
        <td>2.70</td>
        <td>16033.55</td>
        <td>2</td>
    </tr>
</table>



## Observation
- Frontline Burnout: Laboratory Technicians and Sales Executives are the most at-risk groups, making up nearly half of our total leavers (119 people).
- Pay vs. Retention: Research Scientists and Lab Techs have almost identical low salaries (around $3,200), yet Lab Techs are leaving much faster, suggesting their work environment might be tougher.
- The "Unlucky" Department: Even though the HR team is small, their satisfaction is the lowest at 2.56, which is a huge red flag for the department meant to keep others happy.
- Safe at the Top: As expected, Managers and Research Directors have the highest pay and the lowest attrition, showing that financial stability is a massive retention factor.
- Strategy Tip: If we want to fix attrition fast, we shouldn't focus on the whole company; we should specifically target Lab Techs and Sales teams first.

## Query 4: The "Early Warning" List (Tenure vs. Attrition)
- New hires are the most expensive to lose. This query identifies how many employees are leaving within their first 2 years (the "danger zone") compared to long-term employees.


```sql
%%sql
SELECT 
    CASE 
        WHEN YearsAtCompany <= 2 THEN '0-2 Years (New Hire)'
        WHEN YearsAtCompany <= 5 THEN '3-5 Years (Junior)'
        WHEN YearsAtCompany <= 10 THEN '6-10 Years (Senior)'
        ELSE '10+ Years (Veteran)'
    END AS Tenure_Bucket,
    COUNT(*) AS Total_Employees,
    SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) AS Leavers,
    ROUND((SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) * 100.0 / COUNT(*)), 2) AS Attrition_Rate
FROM ibm_hr_data.hr_data
GROUP BY 1
ORDER BY Attrition_Rate DESC;
```

     * mysql+mysqlconnector://root:***@localhost/
    4 rows affected.
    




<table>
    <tr>
        <th>Tenure_Bucket</th>
        <th>Total_Employees</th>
        <th>Leavers</th>
        <th>Attrition_Rate</th>
    </tr>
    <tr>
        <td>0-2 Years (New Hire)</td>
        <td>342</td>
        <td>102</td>
        <td>29.82</td>
    </tr>
    <tr>
        <td>3-5 Years (Junior)</td>
        <td>434</td>
        <td>60</td>
        <td>13.82</td>
    </tr>
    <tr>
        <td>6-10 Years (Senior)</td>
        <td>448</td>
        <td>55</td>
        <td>12.28</td>
    </tr>
    <tr>
        <td>10+ Years (Veteran)</td>
        <td>246</td>
        <td>20</td>
        <td>8.13</td>
    </tr>
</table>



## Observation
- The "New Hire" Crisis: Almost 30% of new hires leave within their first two years, which is more than double the rate of any other group.
- Early Exit Volume: Even though they are the smallest group, new hires account for nearly half of our total leavers (102 out of 237).
- Settling In: Once an employee hits the 3-year mark, the chance of them leaving drops drastically from 30% down to roughly 13%.
- Loyal Veterans: Our "Veteran" employees (10+ years) are incredibly stable, with only 8% attrition, showing that long-term culture is actually very strong.
- The Fix: This tells HR that we don't necessarily have a "company culture" problem; we have an onboarding and recruitment problem.

## Query 5: The "Salary Gap" Analysis (Promotion Lag)
- This query compares people who haven't been promoted in a long time against those who have. We want to see if a "Lack of Career Growth" is driving attrition.


```sql
%%sql
SELECT 
    YearsSinceLastPromotion,
    COUNT(*) AS Total_Employees,
    SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) AS Leavers,
    ROUND(AVG(PercentSalaryHike), 2) AS Avg_Hike_Percent,
    ROUND((SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) * 100.0 / COUNT(*)), 2) AS Attrition_Rate
FROM ibm_hr_data.hr_data
GROUP BY YearsSinceLastPromotion
ORDER BY YearsSinceLastPromotion ASC;
```

     * mysql+mysqlconnector://root:***@localhost/
    16 rows affected.
    




<table>
    <tr>
        <th>YearsSinceLastPromotion</th>
        <th>Total_Employees</th>
        <th>Leavers</th>
        <th>Avg_Hike_Percent</th>
        <th>Attrition_Rate</th>
    </tr>
    <tr>
        <td>0</td>
        <td>581</td>
        <td>110</td>
        <td>15.43</td>
        <td>18.93</td>
    </tr>
    <tr>
        <td>1</td>
        <td>357</td>
        <td>49</td>
        <td>14.97</td>
        <td>13.73</td>
    </tr>
    <tr>
        <td>2</td>
        <td>159</td>
        <td>27</td>
        <td>15.18</td>
        <td>16.98</td>
    </tr>
    <tr>
        <td>3</td>
        <td>52</td>
        <td>9</td>
        <td>15.54</td>
        <td>17.31</td>
    </tr>
    <tr>
        <td>4</td>
        <td>61</td>
        <td>5</td>
        <td>14.84</td>
        <td>8.20</td>
    </tr>
    <tr>
        <td>5</td>
        <td>45</td>
        <td>2</td>
        <td>15.80</td>
        <td>4.44</td>
    </tr>
    <tr>
        <td>6</td>
        <td>32</td>
        <td>6</td>
        <td>15.31</td>
        <td>18.75</td>
    </tr>
    <tr>
        <td>7</td>
        <td>76</td>
        <td>16</td>
        <td>14.74</td>
        <td>21.05</td>
    </tr>
    <tr>
        <td>8</td>
        <td>18</td>
        <td>0</td>
        <td>14.39</td>
        <td>0.00</td>
    </tr>
    <tr>
        <td>9</td>
        <td>17</td>
        <td>4</td>
        <td>13.35</td>
        <td>23.53</td>
    </tr>
    <tr>
        <td>10</td>
        <td>6</td>
        <td>1</td>
        <td>15.00</td>
        <td>16.67</td>
    </tr>
    <tr>
        <td>11</td>
        <td>24</td>
        <td>2</td>
        <td>16.17</td>
        <td>8.33</td>
    </tr>
    <tr>
        <td>12</td>
        <td>10</td>
        <td>0</td>
        <td>15.50</td>
        <td>0.00</td>
    </tr>
    <tr>
        <td>13</td>
        <td>10</td>
        <td>2</td>
        <td>15.20</td>
        <td>20.00</td>
    </tr>
    <tr>
        <td>14</td>
        <td>9</td>
        <td>1</td>
        <td>14.67</td>
        <td>11.11</td>
    </tr>
    <tr>
        <td>15</td>
        <td>13</td>
        <td>3</td>
        <td>15.46</td>
        <td>23.08</td>
    </tr>
</table>



## Observation
- The "Zero-Year" Spike: Interestingly, the highest number of leavers (110 people) occurs right after a promotion or in the first year of a role, suggesting people might be leaving for better titles elsewhere.
- Stagnation Danger: We see another significant climb in the attrition rate (reaching over 21%) once an employee has gone 7 years without a promotion.
- The Sweet Spot: Employees who were promoted roughly 4 to 5 years ago seem the most "settled," with the lowest attrition rates in the dataset.
- Promotion Lag: The data suggests that if a high performer isn't promoted within a 6-year window, their risk of leaving nearly doubles.0
- Income vs. Growth: Since salary hikes remain fairly consistent (around 14-15%), it's clear that career progression, not just the annual raise, is what keeps people engaged.


```python

```
