# Zhanbolot Kydyraliev

**Software engineer** · Kyrgyzstan · [zhanbolotkydyraliev@gmail.com](mailto:zhanbolotkydyraliev@gmail.com)

I study computer science at the American Institute of Technology. Most of my work is on Python backends with FastAPI and PostgreSQL. I also build web and mobile apps with React and Flutter.

## Selected projects

### [NomadAI](https://github.com/LemmingLabs/nomad-ai)

An AI trip planner for Kyrgyzstan. I wrote the [routing models and tests](https://github.com/LemmingLabs/nomad-ai/commit/3ee05b37746c3e2da4f8a90ecd3f65a2765beb81) for multi-stop trips. One test checks the total distance, travel time and estimated cost for Bishkek → Ala-Archa → Chunkurchak.

[Plan a trip](https://nomad-ai-client.vercel.app) · [Business panel](https://nomad-ai-pi.vercel.app)

### [Real Estate Marketplace](https://github.com/Lemming-CS/real-estate-marketplace)

Sellers list homes in US dollars or Kyrgyz som. I built [price filters and sorting](https://github.com/Lemming-CS/real-estate-marketplace/commit/d6dd5075b3bdf7731dbbe58047691cfc7157c17b) that compare listings in som while keeping each seller’s original price and currency.

### [Lore](https://github.com/LoreFam/lore)

Lore lets developers ask questions about a codebase. I helped design the product and implemented [backend authentication](https://github.com/LoreFam/lore/commit/022a677cbfcae44d4112611c2361c36ed26c0003), including tests that verify a token stops working after sign-out.

## Work experience

**AIT Solutions** · Software Engineer · June–September 2026

I was one of three developers on **Sello**, working mostly on the backend and occasionally on the Flutter app.

- I designed the auction flow so one unrealistic bid can’t block everyone else. Sellers can still accept lower offers, and bidders see the bid history without seeing each other’s names or phone numbers.
- I compared Google Cloud costs on workdays and quiet weekends, tracing most weekend spending to AlloyDB. I also set up PostgreSQL in Docker so we could run the backend locally.

## Research in progress

My interest in how DLSS works in games led me to propose a [study on lightweight neural upscaling](https://github.com/991o2o9/An-Ablation-Study-of-Auxiliary-Inputs-for-Lightweight-Neural-Upscaling-in-Real-Time-Rendering) with [Amin Soltobekov](https://github.com/991o2o9).

How much detail can an upscaler recover from the previous frame? Is aligning that frame with motion vectors worth the extra GPU time? Our [experiment plan](https://github.com/991o2o9/An-Ablation-Study-of-Auxiliary-Inputs-for-Lightweight-Neural-Upscaling-in-Real-Time-Rendering/pull/5) compares six input combinations on Qualcomm’s QRISP dataset to measure image quality, runtime and memory use.

---

**Earlier projects** · [Collaborative Task Manager](https://github.com/Lemming-CS/realtime-collaborative-task-manager) ([demo](https://realtime-collaborative-task-manager.vercel.app/)) · [CS50 Finance](https://github.com/Lemming-CS/cs50-finance)
