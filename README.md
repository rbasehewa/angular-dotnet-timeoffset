# Angular + .NET TimeOffset Demo

A full-stack sample project demonstrating best practices for handling timestamps across timezones in modern web applications.

## 🎯 Overview

This project solves a common problem in distributed applications: **how to correctly store and display timestamps when users are in different timezones**. 

The solution demonstrates:
- Storing all timestamps as **UTC** on the backend (.NET 8 Web API)
- Dynamically displaying timestamps in the **user's local timezone** on the frontend (Angular 20)
- Proper timezone conversion without data loss
- RESTful API design with proper date handling

## 🚀 Key Features

- **UTC Storage**: All timestamps stored as UTC in the database/API
- **Automatic Timezone Conversion**: Frontend dynamically converts UTC to user's local time
- **Timezone-Aware Display**: Shows times in user-friendly formats with timezone information
- **RESTful API**: Clean .NET 8 Web API with proper ISO 8601 date serialization
- **Modern Frontend**: Built with Angular 20 using standalone components
- **Type Safety**: Full TypeScript implementation with proper date type handling

## 🏗️ Architecture

```
┌─────────────────────────────────────┐
│         Angular 20 Frontend         │
│                                     │
│  • Receives UTC timestamps          │
│  • Converts to local timezone       │
│  • Displays in user-friendly format │
└──────────────┬──────────────────────┘
               │ HTTP/REST
               │ JSON (ISO 8601)
┌──────────────▼──────────────────────┐
│        .NET 8 Web API               │
│                                     │
│  • Stores UTC timestamps            │
│  • Returns ISO 8601 formatted dates │
│  • Timezone-agnostic data layer     │
└─────────────────────────────────────┘
```

## 🛠️ Tech Stack

### Backend
- **.NET 8** - Latest LTS version
- **ASP.NET Core Web API** - RESTful API framework
- **C# 12** - Modern language features
- **Entity Framework Core** (if applicable)

### Frontend
- **Angular 20** - Latest Angular framework
- **TypeScript 5.0** - Type-safe JavaScript
- **RxJS** - Reactive programming
- **Angular Standalone Components** - Modern Angular architecture

## 📋 Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js](https://nodejs.org/) (v18 or higher)
- [Angular CLI](https://angular.io/cli) (`npm install -g @angular/cli`)

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/rbasehewa/angular-dotnet-timeoffset.git
cd angular-dotnet-timeoffset
```

### 2. Run the Backend (.NET API)

```bash
cd TimezoneApi
dotnet restore
dotnet run
```

The API will start at `https://localhost:5001` (or `http://localhost:5000`)

### 3. Run the Frontend (Angular)

```bash
cd timezone-ui
npm install
ng serve
```

The application will open at `http://localhost:4200`

## 💡 How It Works

### Backend (.NET 8)

The API always stores and returns timestamps in UTC:

```csharp
public class TimeEntry
{
    public int Id { get; set; }
    public DateTime CreatedAt { get; set; } // Always stored as UTC
    public string Description { get; set; }
}

[HttpPost]
public IActionResult CreateEntry([FromBody] TimeEntry entry)
{
    entry.CreatedAt = DateTime.UtcNow; // Force UTC
    // Save to database...
    return Ok(entry);
}
```

### Frontend (Angular 20)

The Angular app receives UTC and converts to local time:

```typescript
export class TimeDisplayComponent {
  entries: TimeEntry[] = [];

  ngOnInit() {
    this.http.get<TimeEntry[]>('/api/entries')
      .subscribe(entries => {
        this.entries = entries.map(entry => ({
          ...entry,
          // JavaScript Date automatically converts UTC to local
          createdAt: new Date(entry.createdAt)
        }));
      });
  }
}
```

Template displays local time:

```html
<div *ngFor="let entry of entries">
  <p>Created: {{ entry.createdAt | date:'medium' }}</p>
  <!-- Shows: "Jan 26, 2026, 2:30:45 PM" in user's timezone -->
</div>
```

## 🎓 Key Concepts Demonstrated

### 1. **Always Store UTC**
- Database and API never store local times
- Eliminates ambiguity during DST transitions
- Enables accurate time calculations

### 2. **ISO 8601 Format**
- API returns dates like `"2026-01-26T14:30:45.123Z"`
- The `Z` indicates UTC (Zulu time)
- Universal standard for date interchange

### 3. **Client-Side Conversion**
- Browser automatically handles timezone conversion
- Respects user's system timezone settings
- No server-side timezone logic needed

### 4. **Date Pipe in Angular**
- Angular's built-in `date` pipe handles formatting
- Automatically uses browser's locale
- Customizable formats (short, medium, long, full)

## 🧪 Testing Different Timezones

You can test timezone handling by:

1. **Changing System Timezone**:
   - Windows: Settings → Time & Language → Date & Time
   - macOS: System Preferences → Date & Time
   - Linux: `timedatectl set-timezone [timezone]`

2. **Browser DevTools**:
   - Open Chrome DevTools
   - Press `Ctrl+Shift+P` (Cmd+Shift+P on Mac)
   - Type "timezone" and select "Show Sensors"
   - Choose a different timezone

3. **Expected Behavior**:
   - Same UTC timestamp from API
   - Different local display time
   - Correct relative time calculations

## 📁 Project Structure

```
angular-dotnet-timeoffset/
├── TimezoneApi/                 # .NET 8 Web API
│   ├── Controllers/
│   │   └── TimeEntriesController.cs
│   ├── Models/
│   │   └── TimeEntry.cs
│   ├── Program.cs
│   └── appsettings.json
│
└── timezone-ui/                 # Angular 20 Frontend
    ├── src/
    │   ├── app/
    │   │   ├── components/
    │   │   ├── services/
    │   │   └── models/
    │   └── environments/
    └── angular.json
```

## 🔧 Configuration

### API Configuration (appsettings.json)

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  },
  "AllowedHosts": "*",
  "Cors": {
    "AllowedOrigins": ["http://localhost:4200"]
  }
}
```

### Angular Environment

```typescript
export const environment = {
  production: false,
  apiUrl: 'https://localhost:5001/api'
};
```

## 🐛 Common Issues & Solutions

### Issue: Dates display as UTC strings
**Solution**: Ensure you're converting string dates to JavaScript `Date` objects:
```typescript
createdAt: new Date(entry.createdAt)
```

### Issue: Times are off by several hours
**Solution**: Check that API is returning dates with `Z` suffix (UTC indicator)

### Issue: CORS errors
**Solution**: Ensure CORS is configured in the .NET API:
```csharp
builder.Services.AddCors(options => {
    options.AddDefaultPolicy(builder => {
        builder.WithOrigins("http://localhost:4200")
               .AllowAnyMethod()
               .AllowAnyHeader();
    });
});
```

## 📚 Learn More

### Related Articles
- [Working with Dates in JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)
- [DateTime in .NET](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)
- [Angular Date Pipe](https://angular.io/api/common/DatePipe)
- [ISO 8601 Standard](https://en.wikipedia.org/wiki/ISO_8601)

### Best Practices
- ✅ Always store timestamps as UTC in the database
- ✅ Use ISO 8601 format for date serialization
- ✅ Convert to local time only on display
- ✅ Use timezone-aware date libraries when needed
- ✅ Consider user's timezone preference for multi-tenant apps

## 🤝 Contributing

Contributions are welcome! This is a reference implementation, so issues and pull requests that improve clarity or demonstrate additional patterns are appreciated.

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Ryan Maddumahewa**
- GitHub: [@rbasehewa](https://github.com/rbasehewa)
- LinkedIn: [ryanmaddumahewa](https://www.linkedin.com/in/ryanmaddumahewa/)
- Website: [ryanmaddumahewa.dev](https://www.ryanmaddumahewa.dev/)

## ⭐ Show Your Support

If this project helped you understand timezone handling in full-stack applications, please give it a star! ⭐

---

**Built with ❤️ using .NET 8 and Angular 20**
