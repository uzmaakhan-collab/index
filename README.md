<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cookie Heaven</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>

<body class="bg-yellow-50 text-gray-800">

  <!-- NAVBAR -->
  <nav class="bg-yellow-600 text-white p-4 shadow">
    <div class="container mx-auto flex justify-between items-center">
      <h1 class="text-2xl font-bold">Cookie Heaven</h1>
      <ul class="flex space-x-6 text-lg">
        <li><a href="#" class="hover:text-yellow-200">Home</a></li>
        <li><a href="#menu" class="hover:text-yellow-200">Menu</a></li>
        <li><a href="#contact" class="hover:text-yellow-200">Contact</a></li>
      </ul>
    </div>
  </nav>

  <!-- HERO SECTION -->
  <section class="text-center py-20 bg-yellow-100">
    <h2 class="text-4xl font-extrabold mb-4">Freshly Baked Cookies</h2>
    <p class="text-xl mb-6">Soft, warm, and made with love every day.</p>
    <button class="bg-yellow-600 text-white px-6 py-3 rounded-lg hover:bg-yellow-700">
      Order Now
    </button>
  </section>

  <!-- COOKIE MENU -->
  <section id="menu" class="container mx-auto py-16">
    <h3 class="text-3xl font-bold text-center mb-10">Our Cookies</h3>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">

      <!-- Cookie 1 -->
      <div class="bg-white shadow rounded-lg p-6 text-center">
        <img
          src="https://images.unsplash.com/photo-1600891964599-f61ba0e24092"
          class="w-full h-40 object-cover rounded"
          alt="Chocolate Chip Cookies"
        />
        <h4 class="text-xl font-semibold mt-4">Chocolate Chip</h4>
        <p class="text-gray-600 mt-2">Classic chewy cookie full of chocolate chips.</p>
        <p class="text-lg font-bold mt-3">$4.99</p>
        <button class="mt-4 bg-yellow-600 text-white px-4 py-2 rounded hover:bg-yellow-700">
          Add to Cart
        </button>
      </div>

      <!-- Cookie 2 -->
      <div class="bg-white shadow rounded-lg p-6 text-center">
        <img
          src="https://images.unsplash.com/photo-1578985545062-69928b1d9587"
          class="w-full h-40 object-cover rounded"
          alt="Oatmeal Cookies"
        />
        <h4 class="text-xl font-semibold mt-4">Oatmeal Raisin</h4>
        <p class="text-gray-600 mt-2">Soft, sweet, and packed with raisins.</p>
        <p class="text-lg font-bold mt-3">$5.49</p>
        <button class="mt-4 bg-yellow-600 text-white px-4 py-2 rounded hover:bg-yellow-700">
          Add to Cart
        </button>
      </div>

      <!-- Cookie 3 -->
      <div class="bg-white shadow rounded-lg p-6 text-center">
        <img
          src="https://images.unsplash.com/photo-1606312619070-df4f7e43e5c4"
          class="w-full h-40 object-cover rounded"
          alt="Peanut Butter Cookies"
        />
        <h4 class="text-xl font-semibold mt-4">Peanut Butter</h4>
        <p class="text-gray-600 mt-2">Rich and creamy peanut butter flavor.</p>
        <p class="text-lg font-bold mt-3">$5.99</p>
        <button class="mt-4 bg-yellow-600 text-white px-4 py-2 rounded hover:bg-yellow-700">
          Add to Cart
        </button>
      </div>

    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact" class="bg-yellow-100 py-16">
    <h3 class="text-3xl font-bold text-center mb-8">Contact Us</h3>
    <div class="flex flex-col items-center">
      <p class="text-lg">📞 Phone: (555) 123-4567</p>
      <p class="text-lg mt-2">📍 Location: Cookie Street, Sweet City</p>
      <p class="text-lg mt-2">📧 Email: hello@cookieheaven.com</p>
    </div>
  </section>

  <!-- FOOTER -->
  <footer class="bg-gray-900 text-white text-center p-4">
    &copy; 2025 Cookie Heaven — All Rights Reserved
  </footer>

</body>
</html>
