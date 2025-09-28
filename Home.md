<html><head></head><body><h1><strong>DeFi App – Technical Overview</strong></h1>
<h2>1. Introduction</h2>
<p>The <strong>DeFi App</strong> is a decentralized lending and borrowing platform built on smart contracts.
It offers <strong>multiple risk-tiered liquidity pools</strong>, allowing lenders to earn yield and borrowers to access stablecoin liquidity.
Higher-risk pools provide higher potential returns but carry greater volatility and liquidation risk.</p>
<hr>
<h2>2. Key Features</h2>
<ul>
<li><strong>Risk-Tiered Pools</strong> – Multiple markets categorized by risk level. Higher-risk pools pay higher yields.</li>
<li><strong>Dynamic Yield</strong> – Depositors earn proportional returns based on pool growth during their staking period.</li>
<li><strong>Automated Accruals</strong> – Earnings are updated automatically before every user action.</li>
<li><strong>Collateralized Borrowing</strong> – Borrowers deposit volatile assets and receive stablecoins up to a set Loan-to-Value (LTV) ratio.</li>
<li><strong>Continuous Interest</strong> – Borrowed funds accrue interest per second until repayment.</li>
<li><strong>Efficient Liquidations</strong> – Undercollateralized positions are liquidated via a DEX interface, rewarding liquidators.</li>
</ul>
<hr>
<h2>3. User Roles and Core Functions</h2>
<h3>3.1 Lenders</h3>
<p>Lenders supply <strong>USDT</strong> (or other supported stablecoins) to earn yield.</p>
<p><strong>Actions</strong></p>
<ul>
<li><strong>Deposit Stablecoins</strong> – Provide USDT to a selected market. ERC-4626 shares are minted based on the depositor's proportion of the pool.</li>
<li><strong>Claim Earnings</strong> – Withdraw accrued interest at any time.</li>
<li><strong>Withdraw Principal</strong> – Redeem stablecoins and burn the corresponding shares.</li>
</ul>
<h3>3.2 Borrowers</h3>
<p>Borrowers deposit volatile crypto assets (e.g., ETH, AVAX) as collateral.</p>
<p><strong>Actions</strong></p>
<ul>
<li><strong>Deposit Collateral</strong> – Lock non-stable assets in a chosen market and accept its terms.</li>
<li><strong>Borrow Stablecoins</strong> – Receive stablecoins up to the market's specified LTV ratio.</li>
<li><strong>Repay Loan</strong> – Repay principal plus accrued interest to close the loan and reclaim the original collateral.</li>
</ul>
<h3>3.3 Platform / Administration</h3>
<p>The protocol itself can:</p>
<ul>
<li>Set key market parameters such as <strong>interest rate per second</strong>, <strong>liquidation threshold</strong>, and <strong>loan-to-value ratio</strong>.</li>
<li>Adjust the <strong>reserve factor</strong>.</li>
<li>Trigger <strong>liquidation</strong> of undercollateralized positions.</li>
</ul>
<hr>
<h2>4. Contract Architecture</h2>
<p>The platform is composed of modular contracts:</p>

Component | Responsibility
-- | --
Router | Main entry point for all user interactions. Forwards calls to the appropriate Market.
Market (Clone) | Handles lending, borrowing, and liquidations for a specific risk pool.
ERC-4626 Vault | Tracks each depositor's share of the pool and handles minting/burning of shares.
DEX Interface | Executes sales of undercollateralized assets during liquidation.


<p>All markets are <strong>clones</strong> of a base implementation to ensure consistent logic and easier upgrades.</p>
<h3>4.1 Contract Interaction Diagram</h3>
<pre><code class="language-mermaid">graph TD
    A[User/Lender] --&gt;|deposit/withdraw| B[Router Contract]
    C[User/Borrower] --&gt;|deposit collateral/borrow/repay| B
    D[Liquidator] --&gt;|liquidate| B
    E[Admin] --&gt;|set parameters| B
    
    B --&gt;|route calls| F[Market Contract Clone 1&lt;br/&gt;Risk Level: Low]
    B --&gt;|route calls| G[Market Contract Clone 2&lt;br/&gt;Risk Level: Medium] 
    B --&gt;|route calls| H[Market Contract Clone 3&lt;br/&gt;Risk Level: High]
    
    F --&gt;|mint/burn shares| I[ERC-4626 Vault 1]
    G --&gt;|mint/burn shares| J[ERC-4626 Vault 2]
    H --&gt;|mint/burn shares| K[ERC-4626 Vault 3]
    
    F --&gt;|liquidation sales| L[DEX Interface]
    G --&gt;|liquidation sales| L
    H --&gt;|liquidation sales| L
    
    L --&gt;|get prices| M[Oracle]
    F --&gt;|get prices| M
    G --&gt;|get prices| M
    H --&gt;|get prices| M
    
    L --&gt;|sell assets| N[External DEX]
    
    F --&gt;|distribute proceeds| O[Protocol Treasury]
    F --&gt;|distribute proceeds| P[Insurance Fund]
    G --&gt;|distribute proceeds| O
    G --&gt;|distribute proceeds| P
    H --&gt;|distribute proceeds| O
    H --&gt;|distribute proceeds| P
    
    style A fill:#e1f5fe
    style C fill:#e8f5e8
    style D fill:#fff3e0
    style B fill:#f3e5f5
    style F fill:#e3f2fd
    style G fill:#fff8e1
    style H fill:#ffebee
</code></pre>
<h3>4.2 Data Flow Summary</h3>
<ol>
<li><strong>User Interactions</strong> flow through the <strong>Router</strong> as the single entry point</li>
<li><strong>Router</strong> forwards calls to the appropriate <strong>Market Contract</strong> based on risk level</li>
<li><strong>Market Contracts</strong> interact with their respective <strong>ERC-4626 Vaults</strong> for share management</li>
<li><strong>Liquidations</strong> are handled through the <strong>DEX Interface</strong> which connects to external markets</li>
<li><strong>Price data</strong> flows from <strong>Oracle</strong> to both Markets and DEX Interface</li>
<li><strong>Liquidation proceeds</strong> are distributed to Treasury, Insurance Fund, and back to Markets</li>
</ol>
<hr>
<h2>5. Contract Interactions</h2>
<h3>5.1 Lender Flow</h3>
<ol>
<li>
<p><strong>Deposit</strong></p>
<ol>
<li>User calls the <strong>Router</strong> to deposit funds into a selected Market.</li>
<li>Funds are transferred to the Market vault.</li>
<li>User accruals are calculated and updated.</li>
<li>ERC-4626 shares are minted and user storage variables updated.</li>
</ol>
</li>
<li>
<p><strong>Withdrawal</strong></p>
<ol>
<li>User calls the Router with the target Market ID.</li>
<li>The Market verifies available funds.</li>
<li>Accrual is calculated and user variables updated.</li>
<li>Required shares are burned.</li>
<li>Funds are returned to the user's wallet.</li>
</ol>
</li>
<li>
<p><strong>Claim Earnings</strong></p>
<ol>
<li>User calls the Router to estimate claimable rewards.</li>
<li>If non-zero, user executes a claim transaction.</li>
<li>Rewards are transferred to the user.</li>
</ol>
</li>
</ol>
<h3>5.2 Borrower Flow</h3>
<ol>
<li>
<p><strong>Deposit Collateral</strong></p>
<ol>
<li>Borrower selects a Market.</li>
<li>Calls the Router to deposit collateral and accept terms.</li>
<li>Once confirmed, borrower can draw stablecoins up to the Market's LTV ratio.</li>
</ol>
</li>
<li>
<p><strong>Repay Loan</strong></p>
<ol>
<li>Borrower provides the loan ID.</li>
<li>Smart contract calculates outstanding principal plus interest.</li>
<li>Borrower repays in full to close the loan.</li>
<li>Original collateral is released.</li>
</ol>
</li>
</ol>
<h3>5.3 Liquidator Flow</h3>
<ol>
<li>
<p>Fetch current market price from an <strong>oracle</strong>.</p>
</li>
<li>
<p>Identify loans within ±0.01% of their liquidation threshold.</p>
</li>
<li>
<p>Call <strong>liquidateLoan</strong> with the loan ID.</p>
</li>
<li>
<p>Collateral is sold via the DEX interface for stablecoins.</p>
</li>
<li>
<p>Proceeds are distributed:</p>
<ul>
<li><strong>10%</strong> to the liquidator as a fee</li>
<li><strong>40%</strong> to the protocol treasury</li>
<li><strong>10%</strong> to the insurance fund</li>
<li><strong>40%</strong> back to the originating market</li>
</ul>
</li>
</ol>
<hr>
<h2>6. Development Roadmap</h2>
<p>The development process follows a staged approach:</p>
<ol>
<li><strong>Define Contract Architecture</strong> – Identify all components and their relationships.</li>
<li><strong>Design Interfaces</strong> – Specify input/output parameters and inherited interface interactions.</li>
<li><strong>Implement Interfaces</strong> – Build and test interface functionality.</li>
<li><strong>Core Development</strong> – Begin smart contract coding.</li>
<li><strong>Unit Testing</strong> – Conduct continuous testing to catch bugs early.</li>
<li><strong>Integrate External Dependencies</strong> – Add oracle price feeds and test in isolation.</li>
<li><strong>End-to-End Testing</strong> – Verify full system behavior.</li>
<li><strong>Event Review</strong> – Ensure sufficient contract events for subgraph indexing.</li>
<li><strong>Deploy to Testnet</strong> – Simulate real-world conditions with block delays.</li>
<li><strong>Write SDK</strong> – Enable seamless frontend and backend integration.</li>
<li><strong>Prepare Subgraph</strong> – Provide analytics and user activity tracking.</li>
<li><strong>Audit Preparation</strong> – Conduct internal reviews and pre-audit checks.</li>
<li><strong>Mainnet Deployment</strong> – Launch the production contracts.</li>
</ol>
<hr>
<h3>Next Steps</h3>
<p>Future iterations may introduce dynamic interest rate models, cross-chain markets, and governance modules to allow token holders to vote on protocol upgrades.</p></body></html>