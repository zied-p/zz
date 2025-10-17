classDiagram
    %% Core Security Monitoring Classes
    class SecurityMonitoringPlatform {
        +String platformId
        +String version
        +Date lastUpdate
        +initializePlatform()
        +shutdown()
        +getStatus()
    }

    class LogCollector {
        +String collectorId
        +List~String~ supportedFormats
        +boolean isActive
        +collectLogs(source: String)
        +parseLogs(rawLogs: String)
        +validateLogFormat(logs: String)
    }

    class MetricsCollector {
        +String collectorId
        +List~String~ metricTypes
        +int collectionInterval
        +collectSystemMetrics(device: Device)
        +collectNetworkMetrics(networkDevice: NetworkDevice)
        +aggregateMetrics(timeRange: TimeRange)
    }

    class NetworkEventMonitor {
        +String monitorId
        +List~String~ monitoredPorts
        +boolean realTimeMode
        +captureNetworkEvents()
        +analyzeTraffic(packet: NetworkPacket)
        +detectAnomalies()
    }

    %% Infrastructure Components
    class Server {
        +String serverId
        +String hostname
        +String ipAddress
        +String os
        +ServerStatus status
        +List~Service~ services
        +getSystemInfo()
        +checkHealth()
    }

    class Device {
        +String deviceId
        +String deviceType
        +String location
        +DeviceStatus status
        +sendHeartbeat()
        +executeCommand(command: String)
    }

    class NetworkDevice {
        +String deviceId
        +String deviceType
        +List~String~ interfaces
        +String firmware
        +getInterfaceStats()
        +configurePort(port: String, config: Config)
    }

    %% Threat Detection and Analysis
    class ThreatDetectionEngine {
        +String engineId
        +List~DetectionRule~ rules
        +ThreatLevel threshold
        +analyzeLogs(logs: List~LogEntry~)
        +analyzeMetrics(metrics: List~Metric~)
        +detectThreats()
        +updateRules(newRules: List~DetectionRule~)
    }

    class RuleEngine {
        +String ruleEngineId
        +List~Rule~ activeRules
        +executeRules(data: EventData)
        +addRule(rule: Rule)
        +removeRule(ruleId: String)
        +validateRule(rule: Rule)
    }

    class DetectionRule {
        +String ruleId
        +String name
        +String condition
        +ThreatLevel severity
        +boolean isActive
        +evaluate(data: EventData)
        +getDescription()
    }

    class ThreatAlert {
        +String alertId
        +String title
        +String description
        +ThreatLevel severity
        +Date timestamp
        +AlertStatus status
        +String sourceId
        +escalate()
        +acknowledge()
        +resolve()
    }

    %% Event Management
    class SecurityEvent {
        +String eventId
        +String eventType
        +Date timestamp
        +String sourceId
        +Map~String,Object~ metadata
        +EventSeverity severity
        +correlate(otherEvents: List~SecurityEvent~)
        +enrich(additionalData: Map)
    }

    class EventInvestigation {
        +String investigationId
        +String eventId
        +String investigatorId
        +Date startTime
        +InvestigationStatus status
        +List~InvestigationStep~ steps
        +addEvidence(evidence: Evidence)
        +createTimeline()
        +generateReport()
    }

    class IncidentResponse {
        +String incidentId
        +String title
        +IncidentSeverity severity
        +Date reportedTime
        +String assignedTo
        +IncidentStatus status
        +escalateIncident()
        +executePlaybook(playbookId: String)
        +updateStatus(newStatus: IncidentStatus)
    }

    class ResponsePlaybook {
        +String playbookId
        +String name
        +String description
        +List~PlaybookStep~ steps
        +ThreatType applicableThreats
        +execute(incident: IncidentResponse)
        +validateSteps()
    }

    %% Dashboard and Visualization
    class SecurityDashboard {
        +String dashboardId
        +String userId
        +List~Widget~ widgets
        +Date lastRefresh
        +renderDashboard()
        +refreshData()
        +exportReport(format: String)
    }

    class AlertVisualization {
        +String visualizationId
        +ChartType chartType
        +TimeRange timeRange
        +generateChart(alerts: List~ThreatAlert~)
        +updateRealTime()
        +applyFilters(filters: Map)
    }

    class RealTimeMonitor {
        +String monitorId
        +int refreshInterval
        +boolean autoRefresh
        +List~MonitorWidget~ widgets
        +startRealTimeUpdates()
        +stopRealTimeUpdates()
        +addWidget(widget: MonitorWidget)
    }

    %% User Management and Security
    class User {
        +String userId
        +String username
        +String email
        +String firstName
        +String lastName
        +Date lastLogin
        +UserStatus status
        +authenticate(password: String)
        +updateProfile(profile: UserProfile)
    }

    class Role {
        +String roleId
        +String roleName
        +String description
        +List~Permission~ permissions
        +addPermission(permission: Permission)
        +removePermission(permissionId: String)
    }

    class Permission {
        +String permissionId
        +String name
        +String resource
        +PermissionType type
        +checkAccess(userId: String, resource: String)
    }

    class AccessControl {
        +String controlId
        +validateAccess(user: User, resource: String)
        +logAccess(userId: String, action: String)
        +enforcePolicy(policy: SecurityPolicy)
    }

    %% Integration and Notifications
    class NotificationService {
        +String serviceId
        +List~NotificationChannel~ channels
        +sendAlert(alert: ThreatAlert, channels: List~String~)
        +configureChannel(channel: NotificationChannel)
        +testNotification(channelId: String)
    }

    class EmailNotification {
        +String smtpServer
        +int port
        +String username
        +boolean useSSL
        +sendEmail(recipient: String, subject: String, body: String)
        +validateConfig()
    }

    class SMSNotification {
        +String provider
        +String apiKey
        +String fromNumber
        +sendSMS(phoneNumber: String, message: String)
        +checkDeliveryStatus(messageId: String)
    }

    class IntegrationAPI {
        +String apiId
        +String endpoint
        +String apiKey
        +ApiType type
        +sendData(data: Object)
        +receiveWebhook(payload: String)
        +testConnection()
    }

    %% Data Models
    class LogEntry {
        +String logId
        +Date timestamp
        +String level
        +String message
        +String source
        +Map~String,Object~ fields
    }

    class Metric {
        +String metricId
        +String name
        +double value
        +String unit
        +Date timestamp
        +String source
    }

    %% Enums
    class ThreatLevel {
        <<enumeration>>
        LOW
        MEDIUM
        HIGH
        CRITICAL
    }

    class AlertStatus {
        <<enumeration>>
        NEW
        ACKNOWLEDGED
        INVESTIGATING
        RESOLVED
        FALSE_POSITIVE
    }

    class IncidentStatus {
        <<enumeration>>
        OPEN
        IN_PROGRESS
        ESCALATED
        RESOLVED
        CLOSED
    }

    %% Relationships
    SecurityMonitoringPlatform ||--o{ LogCollector
    SecurityMonitoringPlatform ||--o{ MetricsCollector
    SecurityMonitoringPlatform ||--o{ NetworkEventMonitor
    SecurityMonitoringPlatform ||--o{ ThreatDetectionEngine

    LogCollector --> Server : monitors
    LogCollector --> Device : monitors
    MetricsCollector --> Server : collects from
    MetricsCollector --> Device : collects from
    NetworkEventMonitor --> NetworkDevice : monitors

    ThreatDetectionEngine ||--o{ RuleEngine
    RuleEngine ||--o{ DetectionRule
    ThreatDetectionEngine --> ThreatAlert : generates

    ThreatAlert --> SecurityEvent : creates
    SecurityEvent --> EventInvestigation : triggers
    EventInvestigation --> IncidentResponse : may create
    IncidentResponse --> ResponsePlaybook : uses

    SecurityDashboard ||--o{ AlertVisualization
    SecurityDashboard ||--o{ RealTimeMonitor
    SecurityDashboard --> User : belongs to

    User ||--o{ Role
    Role ||--o{ Permission
    AccessControl --> User : validates
    AccessControl --> Permission : checks

    NotificationService ||--o{ EmailNotification
    NotificationService ||--o{ SMSNotification
    NotificationService --> ThreatAlert : sends
    NotificationService --> IncidentResponse : notifies

    SecurityMonitoringPlatform --> IntegrationAPI : uses
    LogCollector --> LogEntry : produces
    MetricsCollector --> Metric : produces
