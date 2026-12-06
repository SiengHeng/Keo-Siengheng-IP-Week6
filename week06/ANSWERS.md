# Week 6 – Part D: Answers

**1. Is DELETE still idempotent? Why?**

Yes, DELETE is still idempotent. It means that even if we send the same request many times, the final result is still the same. The first request deletes the event, and sending it again does not change anything because the event is already deleted.

**2. Which program blocks the response when CORS is not configured? Why can curl read it?**

The browser blocks the response because of its security rules called CORS. Our Vue app runs on port 5173, while the API runs on port 3000. Curl can still get the response because it does not have the same CORS restrictions as a browser.

**3. Who creates EventsService, when, and how many are created?**

NestJS creates EventsService automatically when the application starts. It uses something called dependency injection to give the service to the controller. Normally, only one shared instance is created.

**4. Which code refuses the "booked": 50 field?**

The `forbidNonWhitelisted: true` option refuses the request because `booked` is not allowed in CreateEventDto. If we remove this option, the extra field will be removed by `whitelist: true` instead of showing an error.

**5. Why is the seat availability rule in BookingsService?**

Because BookingsService is where we handle the booking rules. The controller only receives requests and sends them to the service. Also, users can send requests without using our Vue form, so the server must check the seats to make sure nobody books more seats than are available.