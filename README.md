# spiral-base-lang

## Universal Principle Architecture for Cross-Domain Experimentation

**spiral-base-lang** is the foundational language and architectural framework for the Spiral Primitives System—a modular, principle-driven approach to building systems that transcend traditional domain boundaries. This base language establishes the core patterns, abstractions, and interfaces that enable seamless integration of specialized primitives across diverse fields including physics, economics, governance, cognition, and beyond.

## Vision

The Spiral system embodies a **universal principle architecture**: rather than building isolated tools for specific domains, we create a unified language where fundamental concepts—relations, units, choices, transformations—are expressed as composable primitives. This enables:

- **Cross-domain experimentation**: Test ideas from one field in another using shared abstractions
- **Modular evolution**: Add new primitives without redesigning the core
- **Conceptual clarity**: Express complex systems through fundamental building blocks
- **Collaborative innovation**: Enable contributors from diverse backgrounds to work together

## Architecture

The base language provides:

### 1. **Core Abstractions**
```python
from spiral_base import Primitive, Domain, Transformation

# Every primitive inherits base capabilities
class CustomPrimitive(Primitive):
    def __init__(self, properties):
        super().__init__()
        self.properties = properties
    
    def transform(self, context):
        # Define how this primitive behaves
        return self.apply_rules(context)
```

### 2. **Module Interface Protocol**
```python
# All spiral modules follow consistent patterns
from spiral_base import ModuleInterface

class MyModule(ModuleInterface):
    required_primitives = ['relation', 'unit']
    
    def register(self, system):
        system.add_transformations(self.get_transformations())
        system.add_validators(self.get_validators())
    
    def compose_with(self, other_module):
        # Enable cross-module interactions
        return CompositeModule(self, other_module)
```

### 3. **Context & Evaluation Engine**
```python
from spiral_base import Context, Evaluator

# Contexts carry domain-specific state
context = Context(
    domain='economics',
    primitives=['choice', 'relation', 'unit'],
    constraints={'time': 'discrete', 'resources': 'finite'}
)

# Evaluator runs transformations
evaluator = Evaluator(context)
result = evaluator.apply(transformation_chain)
```

## Modular Approach

The system is designed as a constellation of specialized modules:

```
spiral-base-lang (core)
├── relation-primitives (connections, dependencies, causality)
├── unit-primitives (measurement, scaling, dimensionality)
├── choice-primitives (decision, optimization, selection)
├── transformation-primitives (change, evolution, adaptation)
└── [future modules...]
```

Each module:
- Implements the base interface
- Provides domain-agnostic primitives
- Can compose with other modules
- Includes validators and transformation rules

## Practical Example: Cross-Domain Application

```python
from spiral_base import System
from relation_primitives import CausalRelation, DependencyGraph
from unit_primitives import QuantityUnit, ScalingRule
from choice_primitives import OptimalChoice, ConstraintSet

# Create a system combining multiple primitive types
system = System('economic_ecology')

# Define relations
resource_flow = CausalRelation(
    source='production',
    target='consumption',
    strength=QuantityUnit(value=100, unit='items/day')
)

# Define choices under constraints
production_choice = OptimalChoice(
    objective='maximize_sustainability',
    constraints=ConstraintSet([
        'carbon_footprint < 1000',
        'cost < budget'
    ])
)

# Compose and evaluate
system.add(resource_flow)
system.add(production_choice)
outcome = system.evaluate(steps=100)
```

## Roadmap

### Phase 1: Foundation (Current)
- [x] Core primitive abstractions
- [x] Module interface protocol
- [ ] Documentation of design patterns
- [ ] Reference implementation

### Phase 2: Core Primitives (Q4 2025)
- [ ] Stabilize relation-primitives
- [ ] Stabilize unit-primitives
- [ ] Stabilize choice-primitives
- [ ] Cross-module integration tests

### Phase 3: Expansion (Q1 2026)
- [ ] transformation-primitives module
- [ ] constraint-primitives module
- [ ] visualization tools
- [ ] Interactive playground/REPL

### Phase 4: Ecosystem (Q2 2026)
- [ ] Domain-specific applications (economics, physics, governance)
- [ ] Community-contributed modules
- [ ] Standard library of common patterns
- [ ] Performance optimization

### Future Directions
- Temporal primitives (time, causality, memory)
- Stochastic primitives (probability, uncertainty)
- Network primitives (graphs, flows, emergence)
- Meta-primitives (reflection, adaptation, learning)

## How to Contribute

We welcome contributions from all disciplines! Whether you're a physicist, economist, philosopher, mathematician, or engineer—your perspective enriches the system.

### Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/Constitutional-Solutions/spiral-base-lang.git
   cd spiral-base-lang
   ```

2. **Install dependencies**
   ```bash
   pip install -e .
   pip install -r requirements-dev.txt
   ```

3. **Run tests**
   ```bash
   pytest tests/
   ```

### Contribution Guidelines

#### Code Contributions
- Follow the module interface protocol
- Add tests for new abstractions
- Document design decisions
- Use type hints for clarity
- Submit PRs with clear descriptions

#### Conceptual Contributions
- Propose new primitive types via issues
- Share cross-domain applications
- Challenge existing abstractions
- Suggest architectural improvements

#### Documentation Contributions
- Add examples from your domain
- Improve explanations
- Create tutorials
- Translate concepts for different audiences

### Code Style

```python
# Use clear, domain-agnostic naming
class RelationPrimitive(Primitive):  # Good
    """Represents a connection between entities."""
    
    def __init__(self, source, target, properties=None):
        self.source = source
        self.target = target
        self.properties = properties or {}

# Avoid domain-specific jargon in base abstractions
class BuyerSellerRelation(Primitive):  # Too specific for base
    pass
```

### Testing Philosophy

```python
import pytest
from spiral_base import Primitive

def test_primitive_composition():
    """Primitives should compose cleanly."""
    p1 = Primitive(id='a')
    p2 = Primitive(id='b')
    composed = p1.compose(p2)
    assert composed.contains(p1)
    assert composed.contains(p2)

def test_cross_domain_invariants():
    """Core properties should hold across domains."""
    # Test with different domain contexts
    for domain in ['physics', 'economics', 'governance']:
        context = Context(domain=domain)
        # Invariants should hold
        assert context.validates(primitive)
```

## Invitation to Cross-Disciplinary Collaboration

This project thrives on diverse perspectives:

- **Physicists**: How do these primitives map to physical laws?
- **Economists**: Can choice primitives capture market dynamics?
- **Political Scientists**: How do relation primitives model governance?
- **Mathematicians**: What formal properties should these structures have?
- **Computer Scientists**: How do we optimize evaluation and composition?
- **Philosophers**: What fundamental concepts are we missing?
- **Artists & Designers**: How should humans interact with these abstractions?

### Open Questions

1. What are the truly fundamental primitives across all domains?
2. How do we balance abstraction with practical usability?
3. What does "composition" really mean for different primitive types?
4. How can we visualize multi-primitive systems?
5. What validation rules should apply universally vs. per-domain?

## Related Repositories

- **[relation-primitives](https://github.com/Constitutional-Solutions/relation-primitives)**: Core abstractions for connections, dependencies, and causality
- **[unit-primitives](https://github.com/Constitutional-Solutions/unit-primitives)**: Measurement, scaling, and dimensional analysis
- **[choice-primitives](https://github.com/Constitutional-Solutions/choice-primitives)**: Decision-making, optimization, and selection under constraints

## Resources

- [Design Philosophy Document](docs/PHILOSOPHY.md) (coming soon)
- [API Reference](docs/API.md) (coming soon)
- [Tutorial: Your First Primitive](docs/tutorials/first-primitive.md) (coming soon)
- [Examples Gallery](examples/) (coming soon)

## Community

- **Discussions**: Use GitHub Discussions for questions and ideas
- **Issues**: Report bugs or propose features
- **Pull Requests**: Submit code, documentation, or examples

## License

MIT License - See LICENSE file for details

## Acknowledgments

This system is inspired by:
- Category theory and universal algebra
- Domain-driven design
- Systems thinking and complexity science
- Cross-disciplinary research methodologies

---

**Join us in building a universal language for understanding and creating complex systems. Every domain has something to teach; every primitive has unlimited potential.**
