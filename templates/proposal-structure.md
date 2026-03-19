# Proposal Structure Template

This is the canonical Gutenberg HTML structure for all FCTO proposals. Replace `{{PLACEHOLDERS}}` with client-specific content. Remove sections that don't apply to the engagement tier.

## Complete Template

```html
<!-- wp:post-title /-->

<!-- wp:group {"layout":{"type":"flex","flexWrap":"nowrap"}} -->
<div class="wp-block-group"><!-- wp:site-logo {"shouldSyncIcon":false,"align":"left"} /-->

<!-- wp:paragraph -->
<p><br><strong>Prepared for:</strong> {{CLIENT_NAME}}<br><strong>Prepared by:</strong> Livio A. Zanardo, Fractional CTO, <em>DoAsRomans</em><br><strong>Issued:</strong> {{ISSUE_DATE}}<br><strong>Expires:</strong> {{EXPIRY_DATE}}</p>
<!-- /wp:paragraph --></div>
<!-- /wp:group -->

<!-- wp:paragraph -->
<p><strong>{{ENGAGEMENT_TAGLINE}}</strong></p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Executive Summary</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>{{EXECUTIVE_SUMMARY}}</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Scope of Services</h2>
<!-- /wp:heading -->

{{SCOPE_SECTIONS}}

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">What&#x2019;s Not Included</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>{{OUT_OF_SCOPE}}</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Expected Outcomes</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>{{OUTCOMES_INTRO}}</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list">{{OUTCOME_ITEMS}}</ul>
<!-- /wp:list -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Timeline</h2>
<!-- /wp:heading -->

<!-- wp:table -->
<figure class="wp-block-table"><table class="has-fixed-layout"><thead><tr><th>Phase</th><th>Duration</th><th>Deliverables</th></tr></thead><tbody>{{TIMELINE_ROWS}}</tbody></table></figure>
<!-- /wp:table -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Investment</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p><strong>Engagement:</strong> {{ENGAGEMENT_TIER}}<br><strong>Fee:</strong> {{FEE}}<br><strong>Terms:</strong> {{PAYMENT_TERMS}}</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>{{INVESTMENT_NOTES}}</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Why CTO-as-a-Service</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>You need strategic technical leadership, but you may not need &#x2014; or be ready for &#x2014; a full-time CTO. CTO-as-a-Service gives you:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Immediate impact</strong>: Zero ramp-up time. I come in with frameworks and pattern recognition from working across startups, non-profits, and mission-driven organizations.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Outcome-based thinking</strong>: I focus on what moves your mission forward, not on logging hours. Decisions are driven by your purpose, not just technical trends.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Culture as Infrastructure</strong>: Technology decisions should reinforce your values and how your team works. I treat your mission, vision, and purpose as the foundation for every technical recommendation.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Flexible commitment</strong>: Scale up or down as your needs evolve. No long-term contracts required.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Next Steps</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>{{NEXT_STEPS}}</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:paragraph -->
<p><em>&#x201C;Waste no more time arguing about what a good person should be. Be one.&#x201D; &#x2014; Marcus Aurelius</em></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>Livio Alessandro Zanardo</strong><br>Fractional CTO, DoAsRomans<br>(786) 972-8523 | <a href="https://doasromans.com/">doasromans.com</a> | <a href="https://doasromans.com/schedule">Schedule a Meeting</a></p>
<!-- /wp:paragraph -->
```

## Scope Section Pattern

Each scope item follows this pattern. Repeat for each phase or deliverable:

```html
<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">{{NUMBER}}. {{PHASE_NAME}}</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p><strong>Deliverable:</strong> {{DELIVERABLE_NAME}}</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>{{SCOPE_ITEM_1}}</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>{{SCOPE_ITEM_2}}</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>{{SCOPE_ITEM_3}}</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->
```

## Outcome Item Pattern

```html
<!-- wp:list-item -->
<li>{{OUTCOME_DESCRIPTION}}</li>
<!-- /wp:list-item -->
```

## Timeline Row Pattern

```html
<tr><td>{{PHASE_NAME}}</td><td>{{DURATION}}</td><td>{{DELIVERABLES}}</td></tr>
```

## Notes

- The **Why CTO-as-a-Service** section is standard across all proposals. Only modify if the user explicitly requests changes.
- The **Marcus Aurelius quote** and contact block are the standard signature. Always include them.
- Default **Next Steps** text: "To move forward, reply to this proposal or schedule a call at doasromans.com/schedule. I&#x2019;m looking forward to working with you."
- Default **Payment Terms**: "50% upfront, 50% upon delivery. Monthly retainers billed at the start of each month."
- The `<!-- wp:post-title /-->` block renders the WordPress post title. The post title should be set to: "Proposal: {{CLIENT_NAME}} — {{ENGAGEMENT_TAGLINE_SHORT}}"
