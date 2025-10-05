// Doc formated by AI

// 🌐 FRONTEND → BACKEND API ENDPOINTS
// ============================================================================
// These are all the API routes used by the frontend to communicate with
// the backend server. 
// Each path is relative to `${process.env.REACT_APP_SERVER}`.
//
// Note: Some routes (like `/degree-reqs/...`) are static file requests.
// ============================================================================

    // --------------------------------------------------------------------------
    // 🟢 Public API 
    // --------------------------------------------------------------------------
    public: {
        feedback: '/feedback',
        session: '/session',
        sectionSchedule: '/section/schedule?subject={subject}&catalog={catalog}',
        getAllDegrees: '/degree/getAllDegrees',
        getAllCourses: '/courses/getallcourses',
        getCoursesByDegree: '/courses/getByDegreeGrouped',
        getDegreeCredits: '/degree/getCredits',
        degreeRequirementsFile: '/degree-reqs/{degreeId}-requirements.txt', // static file
    },

    // --------------------------------------------------------------------------
    // 🔐 Auth API
    // --------------------------------------------------------------------------
    auth: {
        signup: '/auth/signup',
        login: '/auth/login',
        resetPassword: '/auth/reset-password',
    },

    // --------------------------------------------------------------------------
    // 📘 Timeline API
    // --------------------------------------------------------------------------
    timeline: {
        save: '/timeline/save',
        getAll: '/timeline/getAll',
        delete: '/timeline/delete',
    },

    // --------------------------------------------------------------------------
    // 🎓 Exemption API
    // --------------------------------------------------------------------------
    exemption: {
        create: '/exemption/create',
    },

    // --------------------------------------------------------------------------
    // 🧑‍💼 Admin API (not documented)
    // --------------------------------------------------------------------------
    admin: {
        fetchBackups: '/admin/fetch-backups',
        createBackup: '/admin/create-backup',
        restoreBackup: '/admin/restore-backup',
        deleteBackup: '/admin/delete-backup',
        tables: '/admin/tables',
        tableByName: '/admin/tables/{tableName}',
        seedData: '/admin/seed-data',
    },