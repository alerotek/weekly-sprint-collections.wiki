<html>
<body>
<!--StartFragment--><h1 data-start="299" data-end="342">📝 Weekly Sprint Collections Automation-APPSCRIPT AUTOMATION</h1>
<p data-start="343" data-end="383"><strong data-start="343" data-end="383">Built by Kevin Munje – d.light Kenya</strong></p>
<hr data-start="385" data-end="388">
<h2 data-start="390" data-end="413">🚩 Problem Statement</h2>
<p data-start="415" data-end="546">At <strong data-start="418" data-end="435">d.light Kenya</strong>, Territory Sales Executives (TSEs) work daily to recover delinquent accounts. However, before this automation:</p>
<ul data-start="548" data-end="769">
<li data-start="548" data-end="609">
<p data-start="550" data-end="609">Tracking daily TSE performance was manual and inconsistent.</p>
</li>
<li data-start="610" data-end="685">
<p data-start="612" data-end="685">Line managers lacked real-time insights to guide and support their teams.</p>
</li>
<li data-start="686" data-end="769">
<p data-start="688" data-end="769">It was difficult to quantify collection efforts at the cluster or regional level.</p>
</li>
</ul>
<hr data-start="771" data-end="774">
<h2 data-start="776" data-end="793">✅ The Solution</h2>
<p data-start="795" data-end="864">This project automates the <strong data-start="822" data-end="860">Weekly Sprint Collections workflow</strong> by:</p>
<ul data-start="866" data-end="1400">
<li data-start="866" data-end="960">
<p data-start="868" data-end="960">Structuring TSE activities into 7-day sprints with <strong data-start="919" data-end="959">a minimum daily target of 4 accounts</strong>.</p>
</li>
<li data-start="961" data-end="1078">
<p data-start="963" data-end="1078">Logging recovery efforts per account, including <strong data-start="1011" data-end="1031">catch-up balance</strong>, <strong data-start="1033" data-end="1048">amount paid</strong>, and <strong data-start="1054" data-end="1077">timestamped actions</strong>.</p>
</li>
<li data-start="1079" data-end="1201">
<p data-start="1081" data-end="1201">Categorizing accounts by <strong data-start="1106" data-end="1154">delinquency status via dropdowns in Column E</strong> — enabling fast filtering and targeted action.</p>
</li>
<li data-start="1202" data-end="1400">
<p data-start="1204" data-end="1256">Sending <strong data-start="1212" data-end="1242">automated reports 3x daily</strong> to summarize:</p>
<ul data-start="1259" data-end="1400">
<li data-start="1259" data-end="1280">
<p data-start="1261" data-end="1280">Team-level activity</p>
</li>
<li data-start="1283" data-end="1311">
<p data-start="1285" data-end="1311">Individual TSE performance</p>
</li>
<li data-start="1314" data-end="1357">
<p data-start="1316" data-end="1357">Trends by delinquency category (Column E)</p>
</li>
<li data-start="1360" data-end="1400">
<p data-start="1362" data-end="1400">Leaderboards and performance summaries</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1402" data-end="1405">
<h2 data-start="1407" data-end="1431">📊 Key Data Structure</h2>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
Column | Description
-- | --
A | TSE Name / Cluster
B | Account Number
E | Delinquency Category (Dropdown)
G | Amount Paid
H | Catch Up Balance
J | Timestamp (when action was logged)

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button aria-label="Copy Table" class="hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="1698" data-end="1701">
<h2 data-start="1703" data-end="1715">🧠 Impact</h2>
<ul data-start="1717" data-end="2255">
<li data-start="1717" data-end="1854">
<p data-start="1719" data-end="1734"><strong data-start="1719" data-end="1731">For TSEs</strong>:</p>
<ul data-start="1737" data-end="1854">
<li data-start="1737" data-end="1769">
<p data-start="1739" data-end="1769">Clear daily engagement goals</p>
</li>
<li data-start="1772" data-end="1807">
<p data-start="1774" data-end="1807">Personal visibility on progress</p>
</li>
<li data-start="1810" data-end="1854">
<p data-start="1812" data-end="1854">Recognition through performance tracking</p>
</li>
</ul>
</li>
<li data-start="1856" data-end="2062">
<p data-start="1858" data-end="1882"><strong data-start="1858" data-end="1879">For Line Managers</strong>:</p>
<ul data-start="1885" data-end="2062">
<li data-start="1885" data-end="1956">
<p data-start="1887" data-end="1956">Real-time dashboards on collections by cluster &amp; delinquency status</p>
</li>
<li data-start="1959" data-end="2015">
<p data-start="1961" data-end="2015">Data to set targets and allocate support dynamically</p>
</li>
<li data-start="2018" data-end="2062">
<p data-start="2020" data-end="2062">Reduced time spent consolidating reports</p>
</li>
</ul>
</li>
<li data-start="2064" data-end="2255">
<p data-start="2066" data-end="2090"><strong data-start="2066" data-end="2087">For d.light Kenya</strong>:</p>
<ul data-start="2093" data-end="2255">
<li data-start="2093" data-end="2151">
<p data-start="2095" data-end="2151">Region-wide collection efforts quantified week-by-week</p>
</li>
<li data-start="2154" data-end="2210">
<p data-start="2156" data-end="2210">Consistency and accountability across the sales team</p>
</li>
<li data-start="2213" data-end="2255">
<p data-start="2215" data-end="2255">Operational transparency across clusters</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2257" data-end="2260">
<h2 data-start="2262" data-end="2283">🔁 Sprint Workflow</h2>
<ul data-start="2285" data-end="2562">
<li data-start="2285" data-end="2342">
<p data-start="2287" data-end="2342">Sprints begin every <strong data-start="2307" data-end="2317">Monday</strong> and run for <strong data-start="2330" data-end="2341">10 days</strong>.</p>
</li>
<li data-start="2343" data-end="2390">
<p data-start="2345" data-end="2390">Activity is filtered by timestamp (Column J).</p>
</li>
<li data-start="2391" data-end="2491">
<p data-start="2393" data-end="2491">At the end of each cycle, account entries are cleared — <strong data-start="2449" data-end="2490">formulas and formatting are preserved</strong>.</p>
</li>
<li data-start="2492" data-end="2562">
<p data-start="2494" data-end="2562">Weekly reports are emailed automatically using Apps Script triggers.</p>
</li>
</ul>
<hr data-start="2564" data-end="2567">
<h2 data-start="2569" data-end="2586">🛠️ Tech Stack</h2>
<ul data-start="2588" data-end="2755">
<li data-start="2588" data-end="2642">
<p data-start="2590" data-end="2642"><strong data-start="2590" data-end="2607">Google Sheets</strong> for data input and visualization</p>
</li>
<li data-start="2643" data-end="2690">
<p data-start="2645" data-end="2690"><strong data-start="2645" data-end="2667">Google Apps Script</strong> for automation logic</p>
</li>
<li data-start="2691" data-end="2755">
<p data-start="2693" data-end="2755"><strong data-start="2693" data-end="2711">CLASP + GitHub</strong> for version control and script management</p>
</li>
</ul>
<hr data-start="2757" data-end="2760">
<p data-start="2762" data-end="2880">📌 <em data-start="2765" data-end="2880">Built by Kevin Munje to empower d.light Kenya’s Coastal team with visibility, structure, and data-driven support.</em></p><!--EndFragment-->
</body>
</html>