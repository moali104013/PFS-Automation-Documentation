# PFS Automation Management - Complete Documentation

## Project Overview

**Project Name:** PFS Automation Management  
**Organization:** Aereo  
**Purpose:** A full-stack application for managing PFS (Pre-Flight Settings) files for drones, including file storage in AWS S3, drone-to-file mapping, and status management.

**Technology Stack:**
- **Frontend:** React + Vite
- **Backend:** Node.js + Express
- **Database:** MongoDB
- **Cloud Storage:** AWS S3
- **Version Control:** GitLab

---

## Repository Information

**GitLab Repository:** `https://gitlab.com/aarav-unmanned/uav-software/pfs_automation_cloud_platform.git`

---

## Project Structure

```
PFS_AUTOMATION/
├── client/                    # Frontend React application
│   ├── node_modules/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── context/
│   │   ├── pages/
│   │   │   ├── InsertPfs/
│   │   │   │   ├── InsertPfs.css
│   │   │   │   └── InsertPfs.jsx
│   │   │   └── UpdatePfs/
│   │   │       ├── UpdatePfs.css
│   │   │       └── UpdatePfs.jsx
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── .env
│   ├── .gitignore
│   ├── eslint.config.js
│   ├── index.html
│   ├── package.json
│   ├── README.md
│   └── vite.config.js
│
├── server/                    # Backend Node.js application
│   ├── configs/
│   ├── controllers/
│   │   ├── dbSyncController.js
│   │   ├── pfsController.js
│   │   └── retrivePFSController.js
│   ├── middlewares/
│   │   └── upload.js
│   ├── models/
│   │   └── PfsMapping.js
│   ├── node_modules/
│   ├── routes/
│   │   ├── dbSyncRoutes.js
│   │   └── pfsRoutes.js
│   ├── scheduler/
│   ├── scripts/
│   ├── temp/
│   ├── uploads/
│   ├── utils/
│   │   └── s3.js
│   ├── .env
│   ├── package.json
│   └── server.js
│
└── .gitignore
```

---

## Setup Instructions

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB instance (local or cloud)
- AWS Account with S3 bucket configured
- Git

### 1. Clone the Repository

```bash
git clone https://gitlab.com/aarav-unmanned/uav-software/pfs_automation_cloud_platform.git
cd pfs_automation_cloud_platform
```

### 2. Backend Setup

```bash
# Navigate to server directory
cd server

# Install dependencies
npm install

# Create .env file
touch .env
```

**Server Environment Variables (`.env`):**

```properties
MONGODB_URI=<your_mongodb_connection_string>
AWS_ACCESS_KEY_ID=<your_aws_access_key>
AWS_SECRET_ACCESS_KEY=<your_aws_secret_key>
AWS_REGION=ap-south-1
S3_BUCKET_NAME=aereo-pfs-storage
NODE_ENV=production
COMPRESSION_LEVEL=4
BATCH_SIZE=3
PORT=3000
FRONTEND_URL=http://localhost:5173
```

```bash
# Start the backend server
npm run start
```

The backend server will run on `http://localhost:3000`

### 3. Frontend Setup

```bash
# Navigate to client directory (from project root)
cd client

# Install dependencies
npm install

# Create .env file
touch .env
```

**Client Environment Variables (`.env`):**

```properties
VITE_BACKEND_URL=http://localhost:3000
```

```bash
# Start the development server
npm run dev
```

The frontend application will run on `http://localhost:5173` (default Vite port)

---

## Database Schema

### PfsMapping Model

**File:** `server/models/PfsMapping.js`

```javascript
import mongoose from 'mongoose';

const PfsMappingSchema = new mongoose.Schema({
  droneId: { type: String, required: true },
  pfsFileName: { type: String, required: true },
  droneStatus: { type: Boolean, default: true },
  uploadedAt: { type: Date, default: Date.now },
});

export default mongoose.model('PfsMapping', PfsMappingSchema);
```

**Schema Fields:**

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| droneId | String | Yes | - | Drone identifier (format: INP### or ZFR###) |
| pfsFileName | String | Yes | - | Name of PFS file stored in S3 |
| droneStatus | Boolean | No | true | Active/Inactive status |
| uploadedAt | Date | No | Date.now | Upload timestamp |

**Drone ID Format:**
- Must match pattern: `INP###` or `ZFR###` (where ### are digits)
- Examples: `INP001`, `ZFR145`

---

## API Routes Configuration

### 1. PFS Routes

**File:** `server/routes/pfsRoutes.js`

All PFS-related endpoints are prefixed with `/api/pfs` (configured in main server file).

```javascript
import express from 'express';
import upload from '../middlewares/upload.js';
import { 
  bulkInsertPfs,
  previewDevicePfs,
  previewS3Pfs,
  getUnmappedDroneIds,
  getAllMappings,
  updateMappingStatus,
  updateMapping,
  bulkUpdateMappingStatus,
  bulkUpdatePfsMapping,
  bulkDeleteMappings,
  getS3Files,
} from '../controllers/pfsController.js';
import { getPfsFileByDroneId } from '../controllers/retrivePFSController.js';

const router = express.Router();

// Retrieve PFS
router.post('/retrivePFS', getPfsFileByDroneId);

// Bulk insert route
router.post('/bulk-insert', upload.any(), bulkInsertPfs);

// Endpoint to get unmapped drone IDs
router.get('/unmapped-drone-ids', getUnmappedDroneIds); 

// Preview routes
router.post('/preview-device', upload.single('pfsFile'), previewDevicePfs);
router.post('/preview-s3', previewS3Pfs);

// Get S3 files
router.get('/s3-files', getS3Files);

// Update mapping route - handles both file upload and S3 selection
router.put('/update-mapping', upload.single('pfsFile'), updateMapping);

// Get all mappings with status filter
router.get('/mappings', getAllMappings);

// Bulk update mapping status (activate/deactivate)
router.patch('/mappings/bulk-status', bulkUpdateMappingStatus);

// Update single mapping status (activate/deactivate)
router.patch('/mappings/:droneId/status', updateMappingStatus);

// Bulk update PFS files
router.put('/mappings/bulk-update', upload.single('pfsFile'), bulkUpdatePfsMapping);

// Delete mappings
router.delete('/mappings/bulk-delete', bulkDeleteMappings);

export default router;
```

### 2. DB Sync Routes

**File:** `server/routes/dbSyncRoutes.js`

Database synchronization endpoint is prefixed with `/api/db`.

```javascript
import express from "express";
import { syncPfsMapping } from "../controllers/dbSyncController.js";

const router = express.Router();

router.get("/sync", syncPfsMapping);

export default router;
```

---

## Backend API Documentation

### 1. Retrieve PFS Controller

**File:** `server/controllers/retrivePFSController.js`

#### `POST /api/pfs/retrivePFS`

Fetches PFS file content from S3 based on drone ID and status.

**Request Body:**
```json
{
  "query": "INP001"
}
```

**Success Response (200):**
```json
{
  "code": "SUCCESS",
  "message": "PFS file fetched successfully",
  "droneId": "INP001",
  "pfsFileName": "example.pfs",
  "content": "<file_content_string>"
}
```

**Error Responses:**

| Status Code | Error Code | Message |
|-------------|-----------|---------|
| 400 | E4002 | Missing droneId in request |
| 400 | E4001 | Invalid Drone ID format |
| 403 | E4003 | Drone status inactive |
| 404 | E1001 | Drone ID not found |
| 404 | E1002 | PFS mapping not found |
| 404 | E1003 | PFS not found in S3 |
| 500 | E3001 | Internal server error |
| 503 | E2001 | DB server is down |
| 503 | E2002 | S3 is down |

---

### 2. PFS Controller

**File:** `server/controllers/pfsController.js`

This controller contains all APIs used by the frontend pages.

#### APIs Used in InsertPfs Page

##### `GET /api/pfs/s3-files`
**Purpose:** Get all PFS files available in S3 bucket  
**Route Handler:** `getS3Files`

**Response:**
```json
{
  "success": true,
  "files": ["file1.pfs", "file2.pfs", ...]
}
```

##### `GET /api/pfs/unmapped-drone-ids`
**Purpose:** Get all drone IDs that don't have PFS files mapped  
**Route Handler:** `getUnmappedDroneIds`

**Response:**
```json
{
  "success": true,
  "unmappedDrones": ["INP001", "INP002", ...]
}
```

##### `POST /api/pfs/bulk-insert`
**Purpose:** Insert multiple drone-to-PFS mappings at once  
**Route Handler:** `bulkInsertPfs`  
**Middleware:** `upload.any()` - Accepts multiple file uploads

**Request:** Multipart form data with file uploads and mapping data

##### `POST /api/pfs/preview-device`
**Purpose:** Preview PFS file content from a device (uploaded file)  
**Route Handler:** `previewDevicePfs`  
**Middleware:** `upload.single('pfsFile')` - Single file upload

**Request:** Multipart form data with single file
- Form field name: `pfsFile`

##### `POST /api/pfs/preview-s3`
**Purpose:** Preview PFS file content from S3  
**Route Handler:** `previewS3Pfs`

**Request Body:**
```json
{
  "fileName": "example.pfs"
}
```

---

#### APIs Used in UpdatePfs Page

##### `GET /api/pfs/mappings`
**Purpose:** Get all drone-PFS mappings with optional status filter  
**Route Handler:** `getAllMappings`

**Query Parameters:**
- `status` (optional): `true` for active, `false` for inactive, omit for all

**Response:**
```json
{
  "success": true,
  "mappings": [
    {
      "_id": "...",
      "droneId": "INP001",
      "pfsFileName": "file1.pfs",
      "droneStatus": true,
      "uploadedAt": "2025-01-15T10:30:00.000Z"
    }
  ]
}
```

##### `PATCH /api/pfs/mappings/:droneId/status`
**Purpose:** Activate or deactivate a single drone mapping  
**Route Handler:** `updateMappingStatus`

**URL Parameter:**
- `droneId`: The drone identifier (e.g., INP001)

**Request Body:**
```json
{
  "droneStatus": false
}
```

##### `PATCH /api/pfs/mappings/bulk-status`
**Purpose:** Update status for multiple mappings  
**Route Handler:** `bulkUpdateMappingStatus`

**Request Body:**
```json
{
    "mappingIds": ["INP001", "INP002", "INP003"],
  "droneStatus": false
}
```

##### `PUT /api/pfs/update-mapping`
**Purpose:** Update a single drone-PFS mapping  
**Route Handler:** `updateMapping`  
**Middleware:** `upload.single('pfsFile')` - Optional file upload

**Request:** Multipart form data (if uploading new file) or JSON

##### `PUT /api/pfs/mappings/bulk-update`
**Purpose:** Update PFS files for multiple drones  
**Route Handler:** `bulkUpdatePfsMapping`  
**Middleware:** `upload.single('pfsFile')` - Optional file upload

##### `DELETE /api/pfs/mappings/bulk-delete`
**Purpose:** Delete multiple PFS mappings  
**Route Handler:** `bulkDeleteMappings`

**Request Body:**
```json
{
  "mappingIds": ["INP001", "INP002", "INP003"]
}
```

---

### 3. DB Sync Controller

**File:** `server/controllers/dbSyncController.js`

#### `GET /api/db/sync`

Synchronizes database with S3 bucket contents to maintain data consistency.

**Route Handler:** `syncPfsMapping`

---

## Complete API Endpoint Reference

| Method | Endpoint | Purpose | Middleware | Controller |
|--------|----------|---------|------------|------------|
| POST | `/api/pfs/retrivePFS` | Retrieve PFS file by drone ID | - | `getPfsFileByDroneId` |
| GET | `/api/pfs/s3-files` | Get all S3 files | - | `getS3Files` |
| GET | `/api/pfs/unmapped-drone-ids` | Get unmapped drone IDs | - | `getUnmappedDroneIds` |
| POST | `/api/pfs/bulk-insert` | Bulk insert mappings | `upload.any()` | `bulkInsertPfs` |
| POST | `/api/pfs/preview-device` | Preview device PFS file | `upload.single('pfsFile')` | `previewDevicePfs` |
| POST | `/api/pfs/preview-s3` | Preview S3 PFS file | - | `previewS3Pfs` |
| GET | `/api/pfs/mappings` | Get all mappings | - | `getAllMappings` |
| PATCH | `/api/pfs/mappings/:droneId/status` | Update single mapping status | - | `updateMappingStatus` |
| PATCH | `/api/pfs/mappings/bulk-status` | Bulk update status | - | `bulkUpdateMappingStatus` |
| PUT | `/api/pfs/update-mapping` | Update single mapping | `upload.single('pfsFile')` | `updateMapping` |
| PUT | `/api/pfs/mappings/bulk-update` | Bulk update mappings | `upload.single('pfsFile')` | `bulkUpdatePfsMapping` |
| DELETE | `/api/pfs/mappings/bulk-delete` | Bulk delete mappings | - | `bulkDeleteMappings` |
| GET | `/api/db/sync` | Sync database with S3 | - | `syncPfsMapping` |

---

## Frontend Pages

### 1. InsertPfs Page

**Location:** `client/src/pages/InsertPfs/`

**Purpose:** Insert new drone-to-PFS file mappings

**Features:**
- View all available PFS files from S3
- View unmapped drone IDs
- Bulk insert mappings
- Preview PFS files from device or S3
- File upload with validation

**APIs Used:**
- `GET /api/pfs/s3-files` - getS3Files
- `GET /api/pfs/unmapped-drone-ids` - getUnmappedDroneIds
- `POST /api/pfs/bulk-insert` - bulkInsertPfs
- `POST /api/pfs/preview-device` - previewDevicePfs
- `POST /api/pfs/preview-s3` - previewS3Pfs

**Files:**
- `InsertPfs.jsx` - Main component
- `InsertPfs.css` - Styling

---

### 2. UpdatePfs Page

**Location:** `client/src/pages/UpdatePfs/`

**Purpose:** Manage existing drone-PFS mappings

**Features:**
- View all mappings with status filter
- Update drone status (activate/deactivate)
- Bulk status updates
- Update PFS file assignments
- Bulk update PFS files
- Delete mappings
- Preview PFS files from S3

**APIs Used:**
- `POST /api/pfs/preview-s3` - previewS3Pfs
- `GET /api/pfs/mappings` - getAllMappings
- `PATCH /api/pfs/mappings/:droneId/status` - updateMappingStatus
- `PATCH /api/pfs/mappings/bulk-status` - bulkUpdateMappingStatus
- `PUT /api/pfs/update-mapping` - updateMapping
- `PUT /api/pfs/mappings/bulk-update` - bulkUpdatePfsMapping
- `DELETE /api/pfs/mappings/bulk-delete` - bulkDeleteMappings

**Files:**
- `UpdatePfs.jsx` - Main component
- `UpdatePfs.css` - Styling

---

## Middleware

### Upload Middleware

**File:** `server/middlewares/upload.js`

Handles file uploads using Multer for PFS file processing.

**Configuration:**
- Supports single file upload: `upload.single('fieldName')`
- Supports multiple files: `upload.any()`
- File validation and storage configuration
- Temporary file handling

---

## Utilities

### S3 Utility

**File:** `server/utils/s3.js`

**Purpose:** AWS S3 client configuration for file operations

```javascript
import AWS from 'aws-sdk';
import dotenv from 'dotenv';
dotenv.config();

const s3 = new AWS.S3({
  region: process.env.AWS_REGION,
  credentials: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY
  }
});

export default s3;
```

**Operations Supported:**
- Upload files to S3
- Download files from S3
- List files in bucket
- Delete files from S3
- Stream file content

---

## Configuration Details

### Environment Variables Summary

#### Backend (.env)
| Variable | Description | Example |
|----------|-------------|---------|
| MONGODB_URI | MongoDB connection string | `mongodb://localhost:27017/pfs_db` |
| AWS_ACCESS_KEY_ID | AWS access key | - |
| AWS_SECRET_ACCESS_KEY | AWS secret key | - |
| AWS_REGION | AWS region | `ap-south-1` |
| S3_BUCKET_NAME | S3 bucket name | `aereo-pfs-storage` |
| NODE_ENV | Environment mode | `production` |
| COMPRESSION_LEVEL | Compression level for files | `4` |
| BATCH_SIZE | Batch processing size | `3` |
| PORT | Server port | `3000` |
| FRONTEND_URL | Frontend URL for CORS | `http://localhost:5173` |

#### Frontend (.env)
| Variable | Description | Example |
|----------|-------------|---------|
| VITE_BACKEND_URL | Backend URL for API calls | `http://localhost:3000` |

---

## .gitignore Configuration

```
node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
package-lock.json
.env
server/.env
client/.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# Logs
logs
*.log
logs/**/*.log
pids
*.pid
*.seed
*.pid.lock

# Runtime data
lib-cov
coverage
.nyc_output
.grunt
bower_components
.lock-wscript

# Compiled binary addons (node-gyp)
build/Release
```

---

## Running the Application

### Development Mode

**Terminal 1 - Backend:**
```bash
cd server
npm run start
```

**Terminal 2 - Frontend:**
```bash
cd client
npm run dev
```

### Accessing the Application

- **Frontend:** `http://localhost:5173`
- **Backend API:** `http://localhost:3000`

---




## Key Features

1. **Drone Management:** Track and manage drone-to-PFS file mappings
2. **S3 Integration:** Seamless file storage and retrieval from AWS S3
3. **Status Control:** Activate/deactivate drones individually or in bulk
4. **File Preview:** Preview PFS file contents before assignment
5. **Bulk Operations:** Efficient bulk insert, update, and delete operations
6. **Error Handling:** Comprehensive error codes for debugging
7. **Validation:** Drone ID format validation and file type checking
8. **Database Sync:** Automatic synchronization between database and S3

---

## Error Code Reference

| Code | Type | Description |
|------|------|-------------|
| SUCCESS | Success | Operation completed successfully |
| E1001 | Not Found | Drone ID not found in database |
| E1002 | Not Found | PFS mapping not found |
| E1003 | Not Found | PFS file not found in S3 |
| E2001 | Service Down | Database server unavailable |
| E2002 | Service Down | S3 service unavailable |
| E3001 | Server Error | Internal server error |
| E4001 | Validation | Invalid Drone ID format |
| E4002 | Validation | Missing required parameter |
| E4003 | Authorization | Drone status inactive |

---

## Best Practices & Notes

### Drone ID Management
- **Format:** Always use `INP###` or `ZFR###` format
- **Validation:** System automatically validates drone ID format
- **Case Sensitivity:** Drone IDs are case-sensitive

### File Management
- **Naming Convention:** Use descriptive names for PFS files
- **File Types:** Only `.pfs` files are supported
- **Storage:** Files stored in configured S3 bucket

### Status Management
- **Soft Delete:** Deactivate instead of deleting for history
- **Bulk Operations:** Use bulk endpoints for multiple operations
- **Active Status:** Only active drones can retrieve PFS files

### Security
- **Environment Variables:** Never commit `.env` files
- **AWS Credentials:** Use IAM roles with minimal permissions
- **CORS:** Configure `FRONTEND_URL` to restrict API access
- **MongoDB:** Use authentication and network restrictions

---

## Troubleshooting

### Cannot connect to MongoDB
**Solutions:**
- Check `MONGODB_URI` in `.env` file
- Ensure MongoDB service is running
- Verify network connectivity
- Check authentication credentials

### S3 Access Denied
**Solutions:**
- Verify AWS credentials in `.env`
- Check IAM permissions (s3:GetObject, s3:PutObject, s3:ListBucket, s3:DeleteObject)
- Verify bucket name and region

### CORS Errors
**Solutions:**
- Ensure `VITE_BACKEND_URL` is set correctly in client `.env`
- Verify `FRONTEND_URL` in server `.env`
- Clear browser cache

### Invalid Drone ID Format
**Solutions:**
- Verify format matches `INP###` or `ZFR###`
- Check for extra spaces or special characters
- Ensure exactly 3 digits after prefix

---


## Acknowledgments

**Developed by:** Mohammad Ali 
**Organization:** Aereo  
**Project Duration:** July 2025 - November 2025

