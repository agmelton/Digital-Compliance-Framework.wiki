### Dataset Summary
- **Files:** `comments.csv`, `comments_flagged.csv`
- **Records:** 200+ synthetic comments  
- **Fields:** comment_id, platform, comment_text, engagement_rate, pii_flag, pii_type  

### Analytical Pipeline
1. **Preprocessing** – Clean and normalize text data.  
2. **Detection** – Identify potential PII (phone numbers, emails, SSNs) using regex-based filters.  
3. **Aggregation** – Compute flagging rates and engagement metrics by platform.  
4. **Visualization** – Produce clear, high-resolution PNGs (300 dpi) illustrating trends and comparisons.

### Metrics
| Metric | Description | Visualization |
|--------|--------------|----------------|
| Engagement Rate (%) | Average engagement trajectory over time | `engagement_rate_trajectory.png` |
| Platform Comparison | Scaled performance vs. compliance score | `platform_performance_comparison.png` |
| Compliance Score | % of posts passing PII screening | N/A |
