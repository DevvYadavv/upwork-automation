# Assignment Report – Upwork Automation

## Issues Identified & Fixed
1. Apify actor runs asynchronously, causing empty dataset fetches.
   - Fixed using `waitForFinish` parameter.
2. Workflow stopped when dataset returned no items.
   - Fixed using "Always Output Data".
3. AI received placeholder inputs initially.
   - Fixed by fetching dataset items instead of run metadata.
4. Multi-item processing confusion.
   - Resolved by leveraging n8n’s native item handling.

---

## Sample AI-Scored Jobs

1. **Power Automate & n8n Expert**
   - Score: 9/10
   - Priority: High
   - Reason: Strong alignment with automation and workflow expertise.

2. **GoHighLevel Custom Objects Setup**
   - Score: 8/10
   - Priority: High
   - Reason: Requires CRM automation and system integrations.

3. **Public-Facing n8n Web App**
   - Score: 9/10
   - Priority: High
   - Reason: Advanced automation and production deployment.

4. **Automation Workflow Specialist**
   - Score: 9/10
   - Priority: High
   - Reason: Matches AI + automation skill set.

5. **Low-Relevance Job**
   - Score: 0/10
   - Priority: Low
   - Reason: No automation-related requirements.

---

## Future Improvements
- Slack alerts for High-priority jobs
- Budget-based pre-filtering
- Skill-weighted scoring logic
- Retry & error notification system
