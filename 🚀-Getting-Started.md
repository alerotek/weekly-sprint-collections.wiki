<html>
<body>
<!--StartFragment--><p data-start="117" data-end="253">This guide helps you understand how to use, test, and maintain the <strong data-start="184" data-end="224">Weekly Sprint Collections Automation</strong> system at <strong data-start="235" data-end="252">d.light Kenya</strong>.</p>
<hr data-start="255" data-end="258">
<h2 data-start="260" data-end="279">📂 What You Need</h2>
<p data-start="281" data-end="336">Before working with this project, ensure the following:</p>
<ul data-start="338" data-end="646">
<li data-start="338" data-end="494">
<p data-start="340" data-end="494">You have access to the <a data-start="363" data-end="493" rel="noopener" target="_new" class="" href="https://docs.google.com/spreadsheets/d/1-1uqBqzAqnfZlGZgQIspN3uK_xjZEjAOoRsQ9Zmcezs/edit">Weekly Sprint Collections Google Sheet</a>.</p>
</li>
<li data-start="495" data-end="563">
<p data-start="497" data-end="563">You are part of the <strong data-start="517" data-end="551">Coastal TSE or Management team</strong> at d.light.</p>
</li>
<li data-start="564" data-end="646">
<p data-start="566" data-end="646">You are using your official d.light email to access scripts and receive reports.</p>
</li>
</ul>
<hr data-start="648" data-end="651">
<h2 data-start="653" data-end="684">📌 Key Sections in the Sheet</h2>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
Sheet Tab | Purpose
-- | --
WEEKLY-SPRINT_COLLECTIONS | Main data entry sheet for all TSEs
Column A | TSE Name / Cluster assignment
Column B | Account Number
Column E | Delinquency Category (dropdown marker)
Column G | Amount Paid
Column H | Catch Up Balance
Column J | Timestamp of the action

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button aria-label="Copy Table" class="hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="1354" data-end="1357">
<h2 data-start="1359" data-end="1385">🧪 Testing the Workflow</h2>
<p data-start="1387" data-end="1410">Before official launch:</p>
<ul data-start="1411" data-end="1561">
<li data-start="1411" data-end="1466">
<p data-start="1413" data-end="1466">Use <strong data-start="1417" data-end="1435">dummy accounts</strong> to simulate recovery activity.</p>
</li>
<li data-start="1467" data-end="1561">
<p data-start="1469" data-end="1490">Ensure each row logs:</p>
<ul data-start="1493" data-end="1561">
<li data-start="1493" data-end="1509">
<p data-start="1495" data-end="1509">Account worked</p>
</li>
<li data-start="1512" data-end="1525">
<p data-start="1514" data-end="1525">Amount paid</p>
</li>
<li data-start="1528" data-end="1561">
<p data-start="1530" data-end="1561">Correct timestamp (in Column J)</p>
</li>
</ul>
</li>
</ul>
<blockquote data-start="1563" data-end="1679">
<p data-start="1565" data-end="1679">🔄 Test entries will be cleared during official sprint resets, but your formulas and sheet setup will stay intact.</p>
</blockquote>
<hr data-start="1681" data-end="1684">
<h2 data-start="1686" data-end="1705">🗓️ Sprint Logic</h2>
<ul data-start="1707" data-end="1935">
<li data-start="1707" data-end="1757">
<p data-start="1709" data-end="1757">A new <strong data-start="1715" data-end="1732">10-day sprint</strong> starts every <strong data-start="1746" data-end="1756">Monday</strong>.</p>
</li>
<li data-start="1758" data-end="1873">
<p data-start="1760" data-end="1785">Every TSE is expected to:</p>
<ul data-start="1788" data-end="1873">
<li data-start="1788" data-end="1824">
<p data-start="1790" data-end="1824">Work <strong data-start="1795" data-end="1824">at least 4 accounts daily</strong></p>
</li>
<li data-start="1827" data-end="1873">
<p data-start="1829" data-end="1873">Log accurate updates for management tracking</p>
</li>
</ul>
</li>
<li data-start="1874" data-end="1935">
<p data-start="1876" data-end="1935"><strong data-start="1876" data-end="1897">Three auto-emails</strong> are sent daily to summarize progress.</p>
</li>
</ul>
<hr data-start="1937" data-end="1940">
<h2 data-start="1942" data-end="1965">📨 Report Highlights</h2>
<p data-start="1967" data-end="1988">Each report includes:</p>
<ul data-start="1990" data-end="2196">
<li data-start="1990" data-end="2041">
<p data-start="1992" data-end="2041"><strong data-start="1992" data-end="2012">Team Performance</strong>: Daily and cumulative totals</p>
</li>
<li data-start="2042" data-end="2090">
<p data-start="2044" data-end="2090"><strong data-start="2044" data-end="2062">Top Performers</strong>: Ranked by amount collected</p>
</li>
<li data-start="2091" data-end="2146">
<p data-start="2093" data-end="2146"><strong data-start="2093" data-end="2110">TSE Breakdown</strong>: Per-day activity and encouragement</p>
</li>
<li data-start="2147" data-end="2196">
<p data-start="2149" data-end="2196"><strong data-start="2149" data-end="2169">Cluster Insights</strong>: Based on Column E markers</p>
</li>
</ul>
<hr data-start="2198" data-end="2201">
<h2 data-start="2203" data-end="2224">🔁 Reset Mechanism</h2>
<p data-start="2226" data-end="2252">After every 10-day sprint:</p>
<ul data-start="2253" data-end="2366">
<li data-start="2253" data-end="2366">
<p data-start="2255" data-end="2312">A <strong data-start="2257" data-end="2274">script clears</strong> all account entries while preserving:</p>
<ul data-start="2315" data-end="2366">
<li data-start="2315" data-end="2325">
<p data-start="2317" data-end="2325">Formulas</p>
</li>
<li data-start="2328" data-end="2340">
<p data-start="2330" data-end="2340">Formatting</p>
</li>
<li data-start="2343" data-end="2366">
<p data-start="2345" data-end="2366">TSE names in Column A</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2368" data-end="2371">
<h2 data-start="2373" data-end="2394">🛠 Developer Notes</h2>
<ul data-start="2396" data-end="2675">
<li data-start="2396" data-end="2510">
<p data-start="2398" data-end="2510">Scripts are managed using <code data-start="2424" data-end="2431">clasp</code> and synced to <a data-start="2446" data-end="2509" rel="noopener" target="_new" class="" href="https://github.com/alerotek/weekly-sprint-collections">GitHub</a>.</p>
</li>
<li data-start="2511" data-end="2558">
<p data-start="2513" data-end="2558">All Apps Script files are version controlled.</p>
</li>
<li data-start="2559" data-end="2675">
<p data-start="2561" data-end="2615">Sheet-bound scripts run on <strong data-start="2588" data-end="2607">Google Triggers</strong> set at:</p>
<ul data-start="2618" data-end="2675">
<li data-start="2618" data-end="2641">
<p data-start="2620" data-end="2641">Morning (before 8 AM)</p>
</li>
<li data-start="2644" data-end="2653">
<p data-start="2646" data-end="2653">Mid-day</p>
</li>
<li data-start="2656" data-end="2675">
<p data-start="2658" data-end="2675">End-of-day (6 PM)</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2677" data-end="2680">
<p data-start="2682" data-end="2773">📬 <em data-start="2685" data-end="2773">For support or improvements, contact Kevin Munje or raise an issue in the GitHub repo.</em></p>
<!--EndFragment-->
</body>
</html>This guide helps you understand how to use, test, and maintain the Weekly Sprint Collections Automation system at d.light Kenya.

📂 What You Need
Before working with this project, ensure the following:

You have access to the [Weekly Sprint Collections Google Sheet](https://docs.google.com/spreadsheets/d/1-1uqBqzAqnfZlGZgQIspN3uK_xjZEjAOoRsQ9Zmcezs/edit).

You are part of the Coastal TSE or Management team at d.light.

You are using your official d.light email to access scripts and receive reports.

📌 Key Sections in the Sheet
Sheet Tab	Purpose
WEEKLY-SPRINT_COLLECTIONS	Main data entry sheet for all TSEs
Column A	TSE Name / Cluster assignment
Column B	Account Number
Column E	Delinquency Category (dropdown marker)
Column G	Amount Paid
Column H	Catch Up Balance
Column J	Timestamp of the action

🧪 Testing the Workflow
Before official launch:

Use dummy accounts to simulate recovery activity.

Ensure each row logs:

Account worked

Amount paid

Correct timestamp (in Column J)

🔄 Test entries will be cleared during official sprint resets, but your formulas and sheet setup will stay intact.

🗓️ Sprint Logic
A new 10-day sprint starts every Monday.

Every TSE is expected to:

Work at least 4 accounts daily

Log accurate updates for management tracking

Three auto-emails are sent daily to summarize progress.

📨 Report Highlights
Each report includes:

Team Performance: Daily and cumulative totals

Top Performers: Ranked by amount collected

TSE Breakdown: Per-day activity and encouragement

Cluster Insights: Based on Column E markers

🔁 Reset Mechanism
After every 10-day sprint:

A script clears all account entries while preserving:

Formulas

Formatting

TSE names in Column A

🛠 Developer Notes
Scripts are managed using clasp and synced to [GitHub](https://github.com/alerotek/weekly-sprint-collections).

All Apps Script files are version controlled.

Sheet-bound scripts run on Google Triggers set at:

Morning (before 8 AM)

Mid-day

End-of-day (6 PM)

📬 For support or improvements, contact Kevin Munje or raise an issue in the GitHub repo.