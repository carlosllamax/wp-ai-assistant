=== WP AI Assistant ===
Contributors: carlosllamax
Tags: ai, chatbot, assistant, groq, openai, woocommerce, customer support
Requires at least: 5.8
Tested up to: 6.4
Requires PHP: 7.4
Stable tag: 1.5.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Free and open source AI chat assistant for WordPress. Supports Groq, OpenAI, Anthropic. BYOK (Bring Your Own Key). No licenses.

== Description ==

WP AI Assistant adds an intelligent chatbot to your WordPress site that can answer questions about your content, products, and services.

**100 % free and open source.** Every feature is included for everyone: there are no premium versions or licenses. The code lives at https://github.com/carlosllamax/wp-ai-assistant

**Features:**

* 🤖 Multiple AI providers: Groq (free!), OpenAI, Anthropic (Claude)
* 🔑 BYOK (Bring Your Own Key) - use your own API keys
* 🛒 WooCommerce integration - product info & order lookup
* 🔐 Secure order verification (order # + email required)
* 📊 Lead capture with GDPR consent
* 💾 Conversation storage and export
* 🌐 Multilingual support (WPML/Polylang ready)
* 🎨 Customizable appearance (colors, position, messages)
* 📱 Fully responsive design
* 💬 Conversation history
* 🚦 Rate limiting to prevent abuse
* 📈 Analytics events for GA4/GTM
* 🔗 CRM webhooks for integrations
* 🏷️ Optional "Powered by" footer you can hide

**How it works:**

1. Install and activate the plugin
2. Get a free API key from Groq (or use OpenAI/Anthropic)
3. Configure your settings
4. The chat widget appears on your site!

The AI assistant automatically learns about your site by reading your pages, products, and FAQs. It can answer questions about your business without any additional training.

**WooCommerce Integration:**

When WooCommerce is installed, the assistant can:
* Provide information about your products
* Look up order status (requires verification)
* Answer shipping and return questions

== Installation ==

1. Upload the plugin files to `/wp-content/plugins/wp-ai-assistant/`
2. Activate the plugin through the 'Plugins' screen in WordPress
3. Go to 'AI Assistant' in the admin menu
4. Enter your API key and configure settings
5. Enable the assistant

== Frequently Asked Questions ==

= Is this plugin free? =

Yes! The plugin is 100 % free and open source (GPL), with every feature included and no licenses. You need an API key from an AI provider:
- **Groq** - Free tier available with generous limits
- **OpenAI** - Paid, usage-based pricing
- **Anthropic** - Paid, usage-based pricing

= How do I get a Groq API key? =

1. Go to https://console.groq.com/
2. Sign up for a free account
3. Create an API key
4. Paste it in the plugin settings

= Is customer data secure? =

Yes! Order information is only shown after verification with both order number AND email address. No sensitive data is stored or sent to AI providers beyond what's needed to answer questions.

= Can I customize the AI's responses? =

Yes! You can:
- Add custom knowledge in the settings
- Modify the system prompt
- Control what content sources the AI can access

= Does it work with WPML? =

Yes! The plugin is translation-ready and will respond in the user's language when WPML or Polylang is active.

= Is it GDPR compliant? =

Yes! The plugin includes GDPR features:
- Consent checkbox for lead capture
- Data export functionality
- Data deletion/anonymization

== Screenshots ==

1. Chat widget on frontend
2. Admin settings page
3. Order verification flow
4. Mobile responsive design

== Changelog ==

= 1.5.1 =
* Security: replies that copy or talk about the assistant's instructions are no longer shown or saved
* Security: new rules against revealing the instructions or inventing prices, stock, dates or policies
* New: record of blocked replies (when, conversation and reason, never the text)

= 1.5.0 =
* 100 % free, no licenses
* Removed: premium license activation and verification
* Changed: Hide Branding is available to everyone
* Old license data and its daily check are cleaned up automatically

= 1.4.1 =
* Improved: X close button on mobile (replaces minimize line)
* Improved: Smooth bubble hide/show animation
* Improved: More native app-like UX

= 1.4.0 =
* New: Fullscreen chat experience on mobile devices
* New: Slide-up animation like native messaging apps
* New: Body scroll lock on mobile when chat is open
* New: iPhone safe area support (notch and home indicator)
* Improved: Larger touch targets for better accessibility
* Improved: Prevents iOS auto-zoom on input focus

= 1.3.3 =
* Fixed: Chat window height too large on mobile devices
* Added tablet breakpoint with reduced height
* Added support for short screens
* Improved responsive padding

= 1.3.2 =
* Fixed: Product and page links now render correctly as clickable links
* Fixed: Markdown link parsing order (extract before HTML escape)
* Improved: Product context now includes explicit markdown links
* Improved: Page context with same markdown link format
* Improved: Stronger system prompt instructions for links
* Added: Product stock status in context

= 1.3.1 =
* New admin UI redesign with brand colors
* Added header with navigation links to carlosllamax.com
* Added Quick Start, Preview and Support cards in sidebar
* Added PRO badge for premium features
* Fixed: Hide Branding now requires valid license
* Improved accessibility for disabled switches

= 1.3.0 =
* Added Anthropic Claude provider (Sonnet, Haiku, Opus)
* Added GDPR compliance features (consent, export, delete)
* Added analytics events for GA4/GTM integration
* Added CRM webhooks (wpaia_lead_captured, wpaia_message_sent)
* Added error logging system with database storage
* Added token management with automatic context trimming
* Added complete uninstall cleanup
* Enhanced accessibility with ARIA labels and roles
* Security: XSS prevention in chat messages
* Security: Improved input validation (email, phone, message length)
* Security: Secure session ID generation
* Security: Dual rate limiting (IP + conversation)

= 1.2.0 =
* Added conversation storage to database
* Added lead capture system
* Added conversations admin page with search and export

= 1.0.0 =
* Initial release
* Support for Groq, OpenAI, Anthropic
* WooCommerce integration
* Customizable appearance
* Rate limiting
* Order verification

== Upgrade Notice ==

= 1.5.0 =
100 % free, no licenses. Every feature, including Hide Branding, is now available to everyone.

= 1.0.0 =
Initial release of WP AI Assistant.
