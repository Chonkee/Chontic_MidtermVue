<template>
    <nav class="navbar navbar-expand-lg navbar-dark shadow-lg fixed-top">
      <a href="#" class="navbar-brand fw-fold text-success mt-7">DC 301 - Midterm Exam</a>

      <button
      class="navbar-toggler"
      type="button"
      data-bs-toggle="collapse"
      data-bs-target="#navbarNav"
      aria-controls="navbarNav"
      aria-expanded="false"
      aria-label="Toggle Navigation">
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse" id="navbarNav">
        <router-link class="p-2" to="/home">Home</router-link>
        <router-link class="p-2" to="/about">About</router-link>
      </div>
    </nav>

  <div>
    <router-view />
  </div>
</template>
