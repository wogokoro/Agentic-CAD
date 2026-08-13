# Agentic CAD

> Letting an AI agent build and edit real parametric 3D geometry — not a mesh, not a render, an editable CAD model.

This repository is **part of [Agentic-Mechanical-Engineering](https://github.com/wogokoro/Agentic-Mechanical-Engineering)**, an open collection covering how AI agents are changing mechanical design, from requirements through to a manufacturable part. This repository covers one stage of that workflow; the full breakdown is listed below.

Maintained by [WOGO](https://www.wogo.ai/en/) — a Japan startup building the 3D × AI design and manufacturing platform.

WOGO builds production CAD automation in exactly this space — see [AI drafting and CAD design automation](https://www.wogo.ai/en/service/design-automation/) and [3D × AI automated design verification](https://www.wogo.ai/en/service/design-verification/).

## Approaches in use

| Approach | How it works | Where it breaks |
| --- | --- | --- |
| Script generation | Agent writes CadQuery / OpenSCAD / build123d code | Weak on complex fillets and assemblies |
| Native API driving | Agent calls a vendor API (SolidWorks, NX, Fusion) | Vendor lock-in, brittle across versions |
| Kernel-level construction | Direct OpenCascade / Parasolid calls | No feature history unless you build one |
| Template + parameter fill | Agent fills a proven parametric template | Only as flexible as the template |
| Sketch-then-solve | Agent proposes constraints, a solver resolves them | Under-constrained sketches surprise everyone |

## Part of Agentic Mechanical Engineering

This repository is one part of the [Agentic-Mechanical-Engineering](https://github.com/wogokoro/Agentic-Mechanical-Engineering) collection, which breaks down as follows:

| Repository | Focus |
| --- | --- |
| [Agentic-Mechanical-Engineering](https://github.com/wogokoro/Agentic-Mechanical-Engineering) | AI agents across the whole mechanical design workflow, requirements to manufacturable part |
| [Agentic-CAX](https://github.com/wogokoro/Agentic-CAX) | The CAx stack (CAD/CAM/CAE/CAPP/PLM) seen through an agentic lens |
| **Agentic-CAD** *(you are here)* | Agent-driven 3D modeling: parametric features, kernels, scripting APIs |
| [Agentic-CAD-Skills](https://github.com/wogokoro/Agentic-CAD-Skills) | Reusable skills, tools and MCP interfaces that let agents drive CAD |
| [Agentic-CAE](https://github.com/wogokoro/Agentic-CAE) | Agent-driven simulation: meshing, FEA/CFD setup, result interpretation |
| [Agentic-DfM](https://github.com/wogokoro/Agentic-DfM) | Design for Manufacturing: manufacturability, process choice, cost and tolerance |
| [Agentic-Drawing](https://github.com/wogokoro/Agentic-Drawing) | 2D drafting and drawings: generation, GD&T, 2D↔3D, drawing search |
| [Agentic-Design-Review](https://github.com/wogokoro/Agentic-Design-Review) | Automated design review and verification against rules and standards |

## About WOGO

[WOGO Inc.](https://www.wogo.ai/en/) accelerates manufacturing with 3D × AI technology. Our work spans [AI drafting and CAD design automation](https://www.wogo.ai/en/service/design-automation/) and [automated design verification](https://www.wogo.ai/en/service/design-verification/).

- **Website**: <https://www.wogo.ai/en/>
- **Services**: <https://www.wogo.ai/en/service/>
- **Who we are**: <https://www.wogo.ai/en/whoweare/>
- **Contact**: <https://www.wogo.ai/en/contact/>

## License

Apache License 2.0 — see [LICENSE](LICENSE).
