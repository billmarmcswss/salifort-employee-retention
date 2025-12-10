# Salifort Motors Employee Retention Analysis
## Executive Summary

**Prepared for:** Salifort Motors Leadership Team  
**Prepared by:** Bill Matthews, Data Analyst  
**Date:** December 2025  
**Project:** Employee Turnover Risk Analysis

---

## 🎯 Executive Overview

Salifort Motors is experiencing a **23.81% employee turnover rate** (3,571 of 14,999 employees left). This analysis identifies the key drivers of employee attrition and provides a predictive model to identify at-risk employees before they leave.

**Bottom Line:** We can now predict with **98.3% accuracy** which employees are likely to leave, enabling proactive retention interventions that could save millions in recruitment and training costs.

---

## 📊 Key Findings

### 1. Critical Risk Factors Identified

| Risk Factor | Impact | Threshold |
|-------------|--------|-----------|
| **Low Satisfaction** | 75%+ turnover rate | Satisfaction < 0.4 |
| **Overwork** | Elevated attrition | 250+ hours/month |
| **Career Stagnation** | Systemic issue | Only 2.05% promoted in 5 years |
| **Project Load Extremes** | Higher turnover | 2-3 or 6-7 projects |
| **Tenure Cliff** | Highest risk period | 3-5 year employees |

### 2. Model Performance

**Champion Model: Random Forest Classifier**
- **98.3% Accuracy** - Correctly predicts 98 out of 100 cases
- **93.1% Recall** - Identifies 93% of employees who will leave
- **0.99 AUC** - Near-perfect discrimination between stayers and leavers
- **2% False Positive Rate** - Minimal wasted retention efforts

**Business Value:** The model can identify at-risk employees with enough lead time to implement targeted retention strategies.

### 3. Top Predictors of Turnover

**Feature Importance Rankings:**

1. **Satisfaction Level (35.2%)** - Most critical factor by far
2. **Number of Projects (15.8%)** - Workload balance matters
3. **Tenure (14.1%)** - Experience/commitment indicator
4. **Last Evaluation (12.7%)** - Performance feedback quality
5. **Average Monthly Hours (11.9%)** - Work-life balance signal

**Key Insight:** These top 5 features account for ~90% of predictive power and are all actionable by management.

---

## 💡 Strategic Recommendations

### Immediate Actions (0-3 Months)

#### 1. **Implement Satisfaction Monitoring System**
- **Action:** Deploy quarterly satisfaction pulse surveys
- **Trigger:** Alert HR when employee satisfaction drops below 0.4
- **Investment:** Minimal (survey tool + HR process)
- **Expected Impact:** Early warning system for 75% of high-risk cases

#### 2. **Cap Working Hours**
- **Action:** Implement 240-hour monthly maximum
- **Rationale:** Employees working 250+ hours show elevated turnover
- **Implementation:** Manager training + workload rebalancing
- **Expected Impact:** Reduce overwork-driven attrition by 30%

#### 3. **Emergency Career Development Program**
- **Action:** Fast-track promotion process for high performers
- **Rationale:** Only 2.05% promoted in 5 years is unsustainable
- **Target:** Increase to 8-10% annual promotion rate
- **Expected Impact:** Address career stagnation, primary driver of long-tenure departures

### Medium-Term Initiatives (3-12 Months)

#### 4. **Project Load Optimization**
- **Action:** Rebalance project assignments to 4-5 projects per employee
- **Rationale:** Both extremes (2-3 or 6-7 projects) correlate with turnover
- **Implementation:** Resource planning system upgrade
- **Expected Impact:** 15% reduction in project load-driven attrition

#### 5. **3-5 Year Tenure Retention Program**
- **Action:** Targeted interventions for mid-career employees
- **Rationale:** Highest risk period identified in analysis
- **Components:** Career planning sessions, skill development, mentorship
- **Expected Impact:** 25% reduction in mid-career departures

### Long-Term Strategy (12+ Months)

#### 6. **Continuous Monitoring Dashboard**
- **Action:** Deploy real-time employee risk dashboard for managers
- **Features:** Individual risk scores, trend analysis, intervention tracking
- **Technology:** Integrate model into HRIS
- **Expected Impact:** Proactive management culture, sustained retention improvements

---

## 💰 Financial Impact Analysis

### Cost of Current Turnover

**Assumptions:**
- Average replacement cost: $50,000 per employee (recruiting + training + productivity loss)
- Current annual turnover: 3,571 employees (23.81% of 14,999)
- **Annual turnover cost: $178.5 million**

### Projected Savings from Interventions

**Conservative Estimate (20% reduction in preventable turnover):**
- Reduced turnover: ~714 employees retained annually
- **Annual savings: $35.7 million**

**Aggressive Estimate (40% reduction in preventable turnover):**
- Reduced turnover: ~1,428 employees retained annually
- **Annual savings: $71.4 million**

**Investment Required:**
- Satisfaction monitoring system: $200K
- Manager training programs: $500K
- Career development initiatives: $2M
- Dashboard technology: $300K
- **Total Year 1 Investment: ~$3M**

**ROI:** Even conservative estimates show **10-20x return on investment** in Year 1.

---

## 🎯 Success Metrics

### Primary KPIs

| Metric | Current | 6-Month Target | 12-Month Target |
|--------|---------|----------------|-----------------|
| Overall Turnover Rate | 23.81% | 20% | 17% |
| High-Risk Employee Retention | N/A | 75% | 85% |
| Average Satisfaction Score | 0.61 | 0.68 | 0.72 |
| Promotion Rate | 2.05% | 5% | 8% |
| Avg Monthly Hours (flagged cases) | 250+ | <240 | <235 |

### Secondary KPIs
- Manager intervention completion rate
- Employee engagement scores
- Time-to-fill for critical positions
- Internal mobility rate

---

## ⚠️ Limitations & Considerations

### Model Limitations

1. **Historical Data Only:** Model trained on past patterns; may not capture future workforce trends
2. **External Factors Not Captured:** Market conditions, competitor actions, economic changes
3. **Individual Variability:** Personal circumstances may override predicted risk
4. **Self-Fulfilling Risk:** Over-reliance on model could create anxiety

### Ethical Considerations

1. **Privacy:** Individual risk scores must be confidential (manager-level only)
2. **Non-Punitive Use:** Model for support, not surveillance
3. **Human Oversight:** Predictions should inform, not replace, manager judgment
4. **Bias Monitoring:** Regular audits to ensure fair application across departments

### Implementation Risks

1. **Manager Buy-In:** Success requires active manager participation
2. **Change Management:** Cultural shift needed to prioritize retention
3. **Resource Constraints:** Interventions require time and budget
4. **Measurement Lag:** Results may take 6-12 months to materialize

---

## 🚀 Implementation Roadmap

### Phase 1: Foundation (Months 1-3)
- ✅ Deploy satisfaction monitoring system
- ✅ Train managers on model usage and retention strategies
- ✅ Implement working hour caps
- ✅ Launch emergency promotion review

### Phase 2: Scale (Months 4-8)
- ✅ Roll out project load optimization
- ✅ Establish 3-5 year tenure program
- ✅ Integrate model into HRIS
- ✅ Develop manager dashboards

### Phase 3: Optimization (Months 9-12)
- ✅ Refine model with new data
- ✅ Measure intervention effectiveness
- ✅ Adjust strategies based on results
- ✅ Plan for continuous improvement

### Phase 4: Continuous Improvement (12+ Months)
- ✅ Quarterly model retraining
- ✅ Annual strategy review
- ✅ Best practice sharing across departments
- ✅ Integration with broader talent strategy

---

## 📋 Next Steps

**Immediate (This Week):**
1. Executive leadership approval of strategy
2. Budget allocation for Year 1 initiatives
3. Assemble cross-functional implementation team

**Short-Term (This Month):**
4. Select and procure satisfaction survey platform
5. Design manager training curriculum
6. Develop communication plan for employees

**Near-Term (Next Quarter):**
7. Launch pilot program in highest-risk departments
8. Begin model integration with HRIS
9. Establish success metrics tracking system

---

## 📞 Contact & Questions

**Project Lead:** Bill Matthews  
**Email:** billmarmc@gmail.com  
**LinkedIn:** [linkedin.com/in/william-matthews-65a071232](https://linkedin.com/in/william-matthews-65a071232)

For technical details, see the [full analysis notebook](https://github.com/billmarmcswss/salifort-employee-retention) or [detailed model documentation](MODEL_RESULTS.md).

---

## 🎓 Methodology Note

This analysis follows the PACE (Plan–Analyze–Construct–Execute) framework, ensuring a structured, business-aligned approach from problem definition through actionable recommendations. All models were validated using industry-standard techniques, and results were confirmed through multiple evaluation metrics.

---

**This executive summary is designed for presentation to C-suite and senior leadership. For detailed technical specifications, model validation procedures, and code implementation, please refer to the complete analysis notebook.**
