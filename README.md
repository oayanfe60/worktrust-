# WorkTrust Smart Contract - README

## Overview

WorkTrust is a decentralized freelance platform built on Stacks blockchain that combines job management, reputation systems, AI-powered grading, and DAO governance. It enables trustless interactions between clients and freelancers with milestone-based payments, dispute resolution, and community-driven decision-making.

## Features

### 1. User Management & Staking
- **User Registration**: Register as client or freelancer with profile URI
- **Trust Scoring**: Initial trust score of 50 points for all users
- **Token Staking**: Stake STX tokens to increase credibility and participate in DAO

### 2. Job Management
- **Job Creation**: Clients create jobs with milestone-based payment structure
- **Freelancer Assignment**: Direct freelancer assignment or auction-based selection
- **Milestone Tracking**: Break down work into manageable milestones with predefined amounts
- **Status Management**: Track job progress (active, completed, disputed)

### 3. Milestone Submission & AI Grading
- **Work Submission**: Freelancers submit work URIs for each milestone
- **Oracle Grading**: AI-powered scoring system evaluates milestone quality (0-100)
- **Automated Validation**: Smart contract validates submissions against oracle scores

### 4. Dispute Resolution
- **Dispute Raising**: Either party can raise disputes on completed milestones
- **DAO Jury System**: 7-member jury panel votes on dispute resolution
- **Fair Arbitration**: Decentralized voting prevents single-point bias

### 5. Reputation & DID System
- **Reputation NFTs**: Non-fungible reputation tokens with:
  - Trust score (0-100)
  - Win/fail counts
  - Dispute history
- **DID Score**: Composite score combining user trust and reputation (max 100)
- **Dynamic Updates**: Reputation changes based on job outcomes

### 6. Freelancer Auction System
- **Auction Creation**: Freelancers start auctions with minimum bid
- **Competitive Bidding**: Clients place bids, top bidder wins assignment
- **Transparent Pricing**: Real-time bid tracking and highest bidder management

### 7. DAO Governance
- **Proposal Submission**: Create platform proposals with titles
- **Community Voting**: Vote for/against proposals
- **Execution**: Execute passed proposals for protocol updates

### 8. Referral & Subscription
- **Referral Program**: Earn rewards by referring new users
- **Tiered Subscriptions**: Premium tiers with duration-based pricing (10 STX per block)
- **Subscription Tracking**: Expiry management for subscription benefits

## Data Structures

| Map | Purpose |
|-----|---------|
| `users` | Stores user profiles, stakes, and trust scores |
| `jobs` | Job details with client, freelancer, and milestones |
| `submissions` | Milestone submission URIs and statuses |
| `ai-scores` | Oracle grades for each milestone |
| `disputes` | Dispute records with jury votes |
| `rep-nft` | Reputation metrics and history |
| `freelancer-auctions` | Active auctions with bidding info |
| `dao-proposals` | DAO proposals with voting tallies |
| `referrals` | Referral chains for rewards |
| `subscriptions` | User subscription tiers and expiry |

## Public Functions

### User Management
- `register(role, profile-uri)` - Create new user account
- `stake-tokens(amount)` - Deposit STX to increase trust

### Jobs
- `create-job(freelancer, milestones, total)` - Create new job with payment terms
- `submit-milestone(job-id, ms-id, uri)` - Submit work for evaluation

### Grading & Disputes
- `oracle-grade(job-id, ms-id, score)` - AI grades milestone submission
- `raise-dispute(job-id, ms-id)` - Initiate dispute resolution
- `vote-dispute(job-id, ms-id, decision)` - Cast jury vote

### Reputation
- `update-reputation(user, delta)` - Adjust user reputation score
- `get-did-score(user)` - Retrieve composite DID score

### Auctions
- `start-auction(min-bid)` - Launch freelancer auction
- `place-bid(freelancer, amount)` - Submit competitive bid

### DAO
- `submit-proposal(title)` - Create governance proposal
- `vote-proposal(id, vote)` - Vote on active proposal
- `execute-proposal(id)` - Execute passed proposal

### Subscriptions
- `subscribe(tier, duration)` - Purchase subscription
- `refer(new-user)` - Refer new platform member

## Deployment Instructions

1. Place contract in Stacks project: worktrust.clar
2. Deploy using Clarinet: `clarinet deploy`
3. Fund contract with STX for payment processing
4. Initialize oracle endpoint for AI grading

## Future Enhancements

- Multi-signature admin controls
- Escrow timeout mechanisms
- Reputation decay over time
- Advanced NFT metadata standards
- Cross-chain interoperability
