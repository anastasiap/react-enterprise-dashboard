# Roadmap
Estimates are provisional. Work in order; split unfinished stories rather than expanding scope.
## M0 — Foundation
Repository and engineering workflow
### Tooling
- [ ] E0F0S0: Initialize React and TypeScript
- [ ] E0F0S1: Configure linting and CI
## M1 — React Core
Interactive customer directory
### Rendering and identity
- [ ] E1F0S0: Build customer directory and inspect rendering
- [ ] E1F0S1: Experiment with keys and state preservation
### Composition and hooks
- [ ] E1F1S0: Build controlled filters and selection
- [ ] E1F1S1: Extract reusable component patterns
- [ ] E1F1S2: Implement effects and cleanup
- [ ] E1F1S3: Design typed component APIs
## M2 — Architecture
Modular application shell
### Module architecture
- [ ] E2F0S0: Compare folder structures and record ADR
- [ ] E2F0S1: Establish feature boundaries and public APIs
- [ ] E2F0S2: Separate domain logic and data access
### Application shell
- [ ] E2F1S0: Implement nested routing and URL state
- [ ] E2F1S1: Implement error boundaries and accessible UI
## M3 — Data and State
Working customer management workflow
### Server state
- [ ] E3F0S0: Implement API adapter and mock server
- [ ] E3F0S1: Implement cached paginated customer list
- [ ] E3F0S2: Implement mutations and invalidation
- [ ] E3F0S3: Implement optimistic updates and rollback
### Client state
- [ ] E3F1S0: Compare Context Redux and Zustand
- [ ] E3F1S1: Implement Redux Toolkit slices and selectors
- [ ] E3F1S2: Evaluate Zustand in an isolated exercise
### Authentication and forms
- [ ] E3F2S0: Implement simulated authentication and session expiry
- [ ] E3F2S1: Implement protected routes and permissions
- [ ] E3F2S2: Implement validated customer edit form
## M4 — Production Readiness
Tested and profiled application
### Quality
- [ ] E4F0S0: Test component behavior with RTL and MSW
- [ ] E4F0S1: Implement end-to-end workflow tests
- [ ] E4F0S2: Audit accessibility and security
### Performance
- [ ] E4F1S0: Profile rendering and optimize measured bottlenecks
- [ ] E4F1S1: Implement route splitting and Suspense
### Enterprise research
- [ ] E4F2S0: Compare SSR hydration and RSC
- [ ] E4F2S1: Prototype micro-frontend integration
- [ ] E4F2S2: Review legacy React and Redux patterns
## M5 — Portfolio
Public release and engineering case study
### Release
- [ ] E5F0S0: Publish static demo to GitHub Pages
- [ ] E5F0S1: Complete architecture documentation and release
- [ ] E5F0S2: Conduct final technical interview and case study
