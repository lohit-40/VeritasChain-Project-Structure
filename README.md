# VeritasChain-Project-Structure
## Project Description
VeritasChain is a blockchain-powered supply chain tracking application built on Polygon blockchain. It combines traditional email authentication with MetaMask wallet integration, enabling transparent, immutable tracking of products from origin to consumer with IPFS-based certificate verification. Features role-based dashboards for Farmers, Processors, Distributors, and Retailers with smart participant selection for batch transfers.

https://preview-f3ois2rexnnk.devv.app/


## Key Features
- ✅ Email OTP authentication system for user login
- ✅ Animated 3D supply chain visualization on landing page
- ✅ Wallet connection with MetaMask (Polygon network)
- ✅ **Role-based dashboards** for all participants (Farmer, Processor, Distributor, Retailer)
- ✅ **Participant management system** with role assignment
- ✅ **Smart transfer system** with role-based dropdowns (no manual address entry)
- ✅ Automatic status updates based on recipient role
- ✅ Create batches with IPFS certificate uploads (Farmers only)
- ✅ Transfer batch ownership between supply chain participants
- ✅ Real-time batch tracking and monitoring
- ✅ IPFS certificate storage via Pinata
- ✅ Smart contract integration (deployed on Polygon)
- ✅ Transaction history on blockchain
- ✅ Responsive design for all devices
- ✅ Dual authentication: Email OTP + MetaMask wallet

## Supply Chain Roles
1. **Farmer** (Role 0)
   - Can create new batches
   - Can transfer to Processor
   - Dashboard shows owned batches
   
2. **Processor** (Role 1)
   - Receives from Farmer
   - Can transfer to Distributor
   - Dashboard shows processing batches
   
3. **Distributor** (Role 2)
   - Receives from Processor
   - Can transfer to Retailer
   - Dashboard shows distribution batches
   
4. **Retailer** (Role 3)
   - Receives from Distributor
   - Can mark as available for sale
   - Dashboard shows retail batches

## Data Storage
- **Blockchain**: Smart contract on Polygon Mainnet (0x5ceac6cc6fE538C322771Eb3f7168401f3912A3E)
  - Batch data (ID, name, farmer, current owner, status)
  - Transfer history with timestamps
  - Participant management (address, name, role, isAuthorized)
- **IPFS**: Certificate document storage via Pinata
- **Local Storage**: 
  - Wallet address and Pinata API keys (Zustand persist)
  - User session and auth state (Zustand persist)

## Devv SDK Integration
Built-in services:
- ✅ Email OTP Authentication (auth.sendOTP, auth.verifyOTP, auth.logout)

External services: 
- Polygon blockchain via ethers.js
- IPFS storage via Pinata API
- MetaMask wallet connection

## Special Requirements
- Requires MetaMask browser extension for blockchain features
- Requires Pinata API keys for IPFS uploads
- Connected to Polygon Mainnet (Chain ID: 137)
- Smart contract already deployed at: 0x5ceac6cc6fE538C322771Eb3f7168401f3912A3E
- Email authentication for user management and access control
- Contract owner can add participants with specific roles
- Non-authorized wallets cannot access dashboard features

## File Structure

/src
├── lib/
│   ├── utils.ts                 # Utility functions (cn for Tailwind)
│   └── web3.ts                  # Web3 utilities, contract config, IPFS helpers
│
├── store/
│   ├── auth-store.ts           # Zustand store for email auth state
│   └── web3-store.ts           # Zustand store for wallet & Pinata keys
│
├── types/
│   └── index.ts                # TypeScript interfaces (Batch, Participant, ParticipantRole, etc.)
│
├── components/
│   ├── ui/                     # Pre-installed shadcn/ui components (badge added)
│   ├── AuthModal.tsx           # Email OTP authentication modal
│   ├── SupplyChain3D.tsx       # Animated 3D supply chain canvas visualization
│   └── WalletConnect.tsx       # MetaMask wallet connection component
│
├── pages/
│   ├── HomePage.tsx            # Landing page with auth, 3D visualization, features
│   ├── DashboardPage.tsx       # Role-based dashboard showing user's batches & stats
│   ├── ParticipantsPage.tsx    # Manage participants (add roles, view all)
│   ├── CreateBatchPage.tsx     # Create batch with IPFS upload (Farmers only)
│   ├── TransferBatchPage.tsx   # Transfer with role-based participant dropdown
│   ├── TrackingPage.tsx        # Track all batches in real-time
│   ├── SettingsPage.tsx        # Configure Pinata API keys
│   └── NotFoundPage.tsx        # 404 page
│
├── hooks/
│   ├── use-mobile.tsx          # Mobile detection
│   └── use-toast.ts            # Toast notifications
│
├── App.tsx                     # Router configuration with all routes
├── main.tsx                    # Entry point
├── index.css                   # Design system with VeritasChain theme
└── vite-env.d.ts              # TypeScript declarations for window.ethereum

## Smart Contract ABI
Located in: src/lib/web3.ts
Functions:
- createBatch(name, certificateHash) - Creates new batch
- transferBatch(batchId, newOwner, newStatus) - Transfers ownership
- addParticipant(address, name, role) - Adds authorized participant
- deactivateParticipant(address) - Removes authorization
- getBatchCount() - Returns total batch count
- batches(batchId) - Get batch details
- participants(address) - Get participant details

Events:
- BatchCreated - Emitted when batch is created
- BatchTransferred - Emitted when ownership transfers
- ParticipantAdded - Emitted when participant is registered

## Authentication Flow
1. User clicks "Login with Email" on landing page
2. AuthModal opens with email input form
3. User enters email → OTP sent to inbox
4. User enters 6-digit code → verification
5. On success: user info stored in Zustand, modal closes
6. Logout: clears session and auth state

## Transfer Workflow
1. User navigates to Transfer Batch page
2. Select batch from owned batches dropdown
3. Select recipient from **registered participants dropdown** (filtered by role)
4. System automatically determines new status based on recipient role:
   - Farmer → Processor: "Processing"
   - Processor → Distributor: "At Distribution Center"
   - Distributor → Retailer: "Available for Sale"
   - Retailer → Consumer: "Sold to Consumer"
5. Confirm transaction in MetaMask
6. Blockchain records transfer with timestamp

## Dashboard Features by Role
- **Statistics Cards**: Total batches, in transit, completed
- **Quick Actions**: Role-based actions (create, transfer, track)
- **My Batches**: List of currently owned batches
- **Participant Info**: Shows user's role and name badge
- **Authorization Check**: Only authorized participants can access

## Participant Management
- **Owner Access**: Only contract owner can add participants
- **Add Participant Form**: 
  - Wallet address input
  - Name input
  - Role dropdown (Farmer, Processor, Distributor, Retailer)
- **Participants List**: Shows all registered participants with roles and status
- **Visual Indicators**: Role-specific icons and color-coded badges

## 3D Visualization
- Canvas-based animated supply chain journey
- Four stages: Farm → Factory → Warehouse → Retail
- Animated package traveling through supply chain
- Active stage highlighting with glow effects
- Responsive sizing and smooth animations
- Stats cards showing each supply chain stage
