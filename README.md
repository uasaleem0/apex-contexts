# APEX Contexts Repository

This repository contains industry and software type specializations for the APEX (Autonomous Parallel EXecution) development system.

## Overview

APEX agents adapt their behavior based on project context through specialized overlay files. This modular approach keeps the core foundation clean while providing powerful industry and software-specific optimizations.

## Repository Structure

```
contexts/
├── templates/
│   └── base-context-template.md      # Universal requirements for all projects
├── industries/                       # Industry-specific specializations
│   ├── ecommerce-retail-overlay.md
│   ├── saas-overlay.md
│   ├── jewellery-diamonds-overlay.md
│   └── content-creation-smm-overlay.md
└── software/                         # Software type specializations
    ├── websites-cms-overlay.md
    ├── mobile-apps-overlay.md
    ├── web-apps-overlay.md
    └── ecommerce-platforms-overlay.md

agents/
├── apex-context-generator.md         # Generates PROJECT_CONTEXT.md files
└── apex-standards-updater.md         # Quarterly standards monitoring

.claude/commands/
└── apex-quarterly-update.md          # User command for standards updates
```

## Supported Industries

1. **E-commerce & Retail** - Online stores, marketplace integration, payment processing
2. **SaaS** - B2B software, multi-tenancy, subscription management
3. **Jewellery & Diamonds** - Luxury retail, GIA certification, high-value purchases
4. **Content Creation & SMM** - Creator economy, platform integration, monetization

## Supported Software Types

1. **Websites & CMS** - Corporate sites, blogs, WordPress/Drupal platforms
2. **Mobile Apps** - iOS/Android native apps, cross-platform development
3. **Web Apps** - Interactive SPAs, real-time features, complex workflows
4. **E-commerce Platforms** - Shopify/WooCommerce stores, conversion optimization

## Installation

### Option 1: Manual Installation
```bash
# Clone this repository to your Claude setup
git clone https://github.com/uasaleem0/apex-contexts.git ~/Claude/contexts

# The APEX foundation will automatically detect and use contexts
```

### Option 2: Automatic Installation
```bash
# The context generator will automatically clone when needed
# No manual installation required
```

## Usage

The APEX system automatically generates `PROJECT_CONTEXT.md` files by:

1. **Detection**: Analyzing project structure, files, and configuration
2. **Selection**: Identifying industry and software type from detection patterns
3. **Generation**: Combining base template + industry overlay + software overlay
4. **Integration**: All agents inherit specialized behaviors from the context file

## Context Generation Process

```yaml
context_inheritance_pattern:
  base_template: "Universal APEX requirements and agent behaviors"
  industry_overlay: "Industry-specific compliance, workflows, optimizations"
  software_overlay: "Technical patterns, frameworks, platform requirements"
  final_context: "Combined specialized context for all agents"
```

## Quarterly Updates

The system automatically monitors authoritative sources and updates contexts quarterly:

- **Standards Organizations**: W3C, NIST, PCI Security Council
- **Platform Guidelines**: Apple HIG, Google Material Design, platform policies
- **Industry Regulations**: PCI DSS, WCAG, FTC guidelines, sector-specific compliance
- **Best Practices**: Performance benchmarks, security standards, UX patterns

Run `/apex-quarterly-update check` to see what's changed in your industry this quarter.

## Contributing

### Adding New Industries
1. Research industry-specific requirements and best practices
2. Create overlay file following the established pattern
3. Add detection logic to `apex-context-generator.md`
4. Submit pull request with documentation

### Adding New Software Types
1. Analyze technical patterns and requirements for the software type
2. Create overlay file with agent behavior adaptations
3. Update detection patterns in the context generator
4. Test with sample projects and submit PR

### Updating Standards
The quarterly update system handles most standard updates automatically, but manual contributions are welcome for:
- New regulatory requirements
- Emerging best practices
- Industry-specific compliance updates
- Technical standard evolution

## Integration with APEX Foundation

This repository works with the [APEX Foundation](https://github.com/uasaleem0/claude-foundation) to provide:

- **Clean Separation**: Foundation stays universal, contexts provide specialization
- **Modular Installation**: Only install contexts you need
- **Automatic Updates**: Quarterly standards monitoring keeps contexts current
- **Easy Expansion**: Add new industries/software types without touching foundation

## License

MIT License - Same as APEX Foundation

---

**🚀 Context-aware development - APEX agents that understand your industry and software type!**