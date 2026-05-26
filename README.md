# Event Management API

A simple RESTful API built with Flask for managing events.

## Routes

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/events` | Create a new event |
| PATCH | `/events/<id>` | Update an event title |
| DELETE | `/events/<id>` | Delete an event |

## Setup

```bash
pipenv install
pipenv shell
python app.py
```

## Example Requests

**POST /events**
```bash
curl -X POST http://localhost:5000/events \
  -H "Content-Type: application/json" \
  -d '{"title": "Hackathon"}'
```
Response: `{"id": 3, "title": "Hackathon"}` — 201

**PATCH /events/1**
```bash
curl -X PATCH http://localhost:5000/events/1 \
  -H "Content-Type: application/json" \
  -d '{"title": "Hackathon 2025"}'
```
Response: `{"id": 1, "title": "Hackathon 2025"}` — 200

**DELETE /events/2**
```bash
curl -X DELETE http://localhost:5000/events/2
```
Response: empty — 204