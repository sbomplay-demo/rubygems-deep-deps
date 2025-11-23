# RubyGems Deep Dependencies Demo

## Purpose
Demonstrates RubyGems packages with extremely deep dependency trees for SBOM analysis testing.

## What It Demonstrates
- **Deep dependency chains**: 10-15+ levels of transitive dependencies
- **Complex Ruby ecosystem**: Rails, authentication, background jobs, testing frameworks
- **RubyGems ecosystem**: How Ruby gems create extensive dependency graphs

## Packages Included

### rails (~> 7.1.0)
- **Depth**: 12-15+ levels
- **Why deep**: Meta-gem for Rails framework with ActiveRecord, ActionView, ActiveJob, etc.
- **Example chain**: rails → actionpack → rack → various middleware → utilities

### devise (~> 4.9)
- **Depth**: 10-12 levels
- **Why deep**: Authentication with bcrypt, ORM integration, warden, responders
- **Example chain**: devise → warden → rack → various security and session gems

### sidekiq (~> 7.2)
- **Depth**: 10-12 levels
- **Why deep**: Background jobs with Redis, connection pooling, middleware
- **Example chain**: sidekiq → redis-client → connection_pool → various utilities

### rspec-rails (~> 6.1)
- **Depth**: 12-15+ levels
- **Why deep**: Testing framework with rspec-core, rspec-expectations, rspec-mocks, rails integration
- **Example chain**: rspec-rails → rspec-core → rspec-support → diff-lcs → various utilities

### capybara (~> 3.39)
- **Depth**: 12-15+ levels
- **Why deep**: Integration testing with browser drivers, XPath, CSS selectors
- **Example chain**: capybara → rack-test → rack → nokogiri → various parsers

### puma (~> 6.4)
- **Depth**: 8-10 levels
- **Why deep**: Web server with nio4r for non-blocking I/O
- **Example chain**: puma → nio4r → native extensions → various utilities

### pg (~> 1.5)
- **Depth**: 8-10 levels
- **Why deep**: PostgreSQL adapter with native extensions
- **Example chain**: pg → native C extensions → various database utilities

### shakapacker (~> 7.2)
- **Depth**: 10-12 levels
- **Why deep**: Webpack integration with Rails asset pipeline
- **Example chain**: shakapacker → railties → thor → various utilities

### pundit (~> 2.3)
- **Depth**: 8-10 levels
- **Why deep**: Authorization with policy objects, ActiveSupport integration
- **Example chain**: pundit → activesupport → various Rails utilities

### kaminari (~> 1.2)
- **Depth**: 10-12 levels
- **Why deep**: Pagination with ActiveRecord/Mongoid support, I18n
- **Example chain**: kaminari → kaminari-core → activesupport → various utilities

### carrierwave (~> 3.0)
- **Depth**: 10-12 levels
- **Why deep**: File uploads with image processing, cloud storage integration
- **Example chain**: carrierwave → ssrf_filter → addressable → various utilities

### ransack (~> 4.1)
- **Depth**: 10-12 levels
- **Why deep**: Search forms with ActiveRecord integration, query building
- **Example chain**: ransack → activerecord → arel → various database utilities

### Development/Test Gems
- **factory_bot_rails**: Fixture replacement with deep Rails integration
- **faker**: Data generation with i18n, various locale data
- **rubocop**: Code analysis with AST parsing, many cops
- **rubocop-rails**: Rails-specific cops extending rubocop
- **simplecov**: Code coverage with HTML formatting
- **webmock**: HTTP stubbing with various adapters

## Expected SBOM Characteristics
- **Total dependencies**: 150-250+ gems (direct + transitive)
- **Dependency depth**: Maximum 12-15 levels
- **Ecosystems detected**: RubyGems
- **License variety**: Mix of MIT, BSD, Apache-2.0, Ruby License
- **Native extensions**: Some gems (pg, nokogiri, nio4r) include C extensions
- **Rails ecosystem**: Many gems depend on Rails sub-frameworks (ActiveSupport, ActiveRecord, etc.)

## Gemfile Format
The `Gemfile` uses Ruby DSL syntax:
- `source`: RubyGems server
- `ruby`: Ruby version constraint
- `gem`: Dependency declaration with version constraint
- `group`: Group dependencies by environment
- `~> 7.1.0`: Pessimistic version constraint (`>= 7.1.0, < 7.2.0`)

## Usage with GitHub Dependency Graph
1. Push this repository to GitHub
2. Enable Dependency Graph in repository settings (Settings → Security & analysis)
3. GitHub will automatically parse `Gemfile`
4. Analyze with SBOM Play to see the full dependency tree

## Testing Notes
- Rails projects typically have 100-200+ gem dependencies
- Many gems depend on ActiveSupport for utility methods
- Native extension gems (pg, nokogiri) add platform-specific dependencies
- Rubocop and testing frameworks add many transitive dependencies
- GitHub Dependency Graph may take several minutes to process Rails projects
- The `Gemfile.lock` file (not needed for this demo) pins exact versions
- Some gems may have different dependencies on different Ruby versions

