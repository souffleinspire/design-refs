# Query Playbook

## Common component translations

- 底部弹窗: bottom sheet, bottom drawer, action sheet
- 操作面板: action sheet, actions panel, command menu
- 按钮组: button group, grouped buttons, action group
- 主按钮: primary CTA, primary button
- 次按钮: secondary CTA, secondary button, ghost button, text button
- 账户选择: account selection, account selector, account switcher
- 支付方式选择: payment method selector, payment method bottom sheet
- 买入: buy, purchase, invest, subscribe
- 转账: transfer, send money, deposit, withdraw
- 确认页: confirmation, review screen, order confirmation
- 金融 App: finance app, fintech app, banking app, investment app, wealth app, wallet app

## Search URL templates by platform

| Platform | Template | Spaces | Query language | Best for |
|----------|----------|--------|----------------|----------|
| Dribbble | `https://dribbble.com/search/{query}` | `-` | English | concept shots, mobile components, style |
| Behance | `https://www.behance.net/search/projects/{query}` | `%20` | English | case studies, design systems, full flows |
| Pinterest | `https://www.pinterest.com/search/pins/?q={query}` | `%20` | English | style/mood expansion, cross-domain |
| Figma Community | `https://www.figma.com/community/search?query={query}&resource_type=files` | `%20` | English | reusable UI kits, components, templates |
| ZCool 站酷 | `https://www.zcool.com.cn/search/content?word={query}` | `%20` | **中文** | 国内审美、KV/banner、插画、品牌、国产 App |
| OnePageLove | `https://onepagelove.com/tag/{tag}` (or `/inspiration`) | tag slug | English | landing / one-page marketing sites |

## Useful Dribbble search URLs

- https://dribbble.com/search/bottom-sheet-actions
- https://dribbble.com/search/bottom-sheet-buttons
- https://dribbble.com/search/mobile-action-sheet
- https://dribbble.com/search/mobile-bottom-sheet-ui
- https://dribbble.com/search/finance-app-bottom-sheet
- https://dribbble.com/search/fintech-app-action-sheet
- https://dribbble.com/search/account-selection-mobile-ui
- https://dribbble.com/search/payment-method-bottom-sheet
- https://dribbble.com/search/grouped-buttons-mobile-ui
- https://dribbble.com/search/primary-secondary-cta-mobile

## Same query across Tier 1 platforms

Query `finance app bottom sheet`:

- https://dribbble.com/search/finance-app-bottom-sheet
- https://www.behance.net/search/projects/finance%20app%20bottom%20sheet
- https://www.pinterest.com/search/pins/?q=finance%20app%20bottom%20sheet
- https://www.figma.com/community/search?query=finance%20app%20bottom%20sheet&resource_type=files

## ZCool 站酷 (Chinese queries only)

- https://www.zcool.com.cn/search/content?word=金融App%20界面
- https://www.zcool.com.cn/search/content?word=支付%20弹窗
- https://www.zcool.com.cn/search/content?word=理财%20App%20UI
- https://www.zcool.com.cn/search/content?word=账户%20选择%20页面

## OnePageLove (tag browsing)

- https://onepagelove.com/tag/fintech
- https://onepagelove.com/tag/finance
- https://onepagelove.com/tag/app
- https://onepagelove.com/inspiration

## Search expansion patterns

When exact structure is too specific, search adjacent patterns:

- account selection card UI
- payment method selector UI
- wallet account switcher
- choose account mobile UI
- investment purchase mobile UI
- checkout payment method mobile UI

## Ranking rubric

Score each reference 1-5:

1. Component match
2. Structural match
3. Hierarchy match
4. Scenario match
5. Practicality
6. Visual quality

Prioritize total score, but reject anything with component match below 3 unless it offers a very useful structural analogy.
