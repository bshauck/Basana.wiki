
dark-pink dark-green dark-blue dark-red dark-teal dark-brown dark-orange dark-purple dark-warm-gray light-pink light-green light-blue light-red light-teal light-brown light-orange light-purple light-warm-gray none
Color (possibly use Enum instead of table)
    id: integer pk
    name: string(50) nn unique

'list' (board calendar timeline)
ViewType (possibly use Enum instead of table)
    id: integer pk
    type: string(20) nn unique

(pending, approved, rejected, changes_requested) task
(on_track, at_risk, off_track, on_hold, completed) project
Status (possibly use Enum instead of table)
    id: integer.pk
    state: string(20) nn unique

ProjectIcon (possibly use Enum instead of table)
    id: integer pk
    url: string(255) nn

User
    id: integer pk
    email: string(255) containing '@' and after '." and at least 1 alpha character after '.'
    hashed_password: bytechar

Profile 1-1 with User (possibly put all in User)
    id: integer
    login: integer fk login.id
    name: string(50) nn
    photo: string(255)
    color: 'string'

Workspace 1-M projects, 1-M User member, 1-1 User owner
    id: integer pk
    owner: integer fk user.id (creation time only)
    name: string(50) nn unique

UserMemberWorkspace
    userId: integer fk user.id
    workspaceId: integer fk workspace.id

Project 1-M Sections, 1-M tasks, 1-M users (members-followers)
    id: integer pk
    owner: fk user.id
    workspace: fk workspace.id (creation time only)
    name: string(50) nn unique
    description (notes): string | null
    public: boolean true if members can see besides owner
    view: string enum: 'list' (board calendar timeline)
    start: datestring | null
    due: datestring | null
    completed: boolean default: false
    completedOn: datestring | null
    completedBy: fk user.id
    createdAt: datetime
    updatedAt (modified_at): datetime (not for task/comment changes--joins)
backfilled
    members: [user.id,]
    sections: [section.id,]
    tasks: [task.id, ]

UserMemberProject
    userId: integer fk user.id
    projectId: integer fk project.id

UserColorProject (user preferences about how to view that project)
    userId: integer fk user.id
    projectId: integer fk project.id
    color: string enum or fk color.id
    icon: enum or fk projectIcon.id

Section (muset be >= 1 for a project) M-1 Project, 1-M Tasks
    id: integer pk
    name: string
    createdAt: datetime
    index: integer (indicates where section is in relation to others)

Task
    id: integer pk
    projectId: integer fk project.id
    sectionId: integer fk section.id
    owner: integer fk user.id
    assignee: integer fk user.id
    title: string(50)
    description (notes): text
    dueDate: datestring
    statuses: [string enum or fk status.id]
    sectionIndex: integer
    createdAt: datetime
    updatedAt: datetime
    completed: boolean
    approval_status: string (pending, approved, rejected, changes_requested) pending/approved === completed: false/true
    completed_at: date | null
    completed_by: integer fk user.id (marked it as completed_on)
    due_on: datestring| null (not with due_at)






backfilled for Task (FUTURE)
    subtasks: unsure if separate table, or same as tasks
    comments: [integer fk comment.id]

comment (tag) (FUTURE)
    id: integer pk
    workspaceId: integer fk workspace.id
    taskId: integer fk
    creator: integer fk user.id
    name: string
    description (notes): string
    date: date
    createdAt: datetime
    updatedAt: datetime
backfilled
    followers: [user.id,]
    workspace:

UserLikeTask (FUTURE)
    userId: integer fk user.id
    taskId: interger fk task.id

UserFollowProject (FUTURE)
    userId: integer fk user.id
    projectId: integer project.id

Other FUTURE tables: Organization, Team, Portfolio, Role

Future attributes
    Project
        archived: boolean (generally not shown if archived)

    Task
        actual_time_minutes: integer
        due_at: UTCdatetimestring | null (not with due_on)
    backfilled
        dependencies: [tasks this task depends upon]
        dependents: [tasks which depend upon this task]
