<template>
    <div class="min-h-screen bg-gray-100">
        <!-- Navbar -->
        <nav class="bg-white border-b border-gray-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex justify-between h-16">
                    <div class="flex">
                        <!-- Logo -->
                        <div class="flex-shrink-0 flex items-center">
                            <a :href="route('dashboard')" class="text-xl font-bold text-blue-600">
                                Campus Digital
                            </a>
                        </div>

                        <!-- Navigation Links -->
                        <div class="hidden sm:ml-6 sm:flex sm:space-x-8">
                            <a 
                                :href="route('dashboard')"
                                :class="[
                                    'inline-flex items-center px-1 pt-1 border-b-2 text-sm font-medium',
                                    estaActiva('dashboard') 
                                        ? 'border-blue-500 text-gray-900' 
                                        : 'border-transparent text-gray-500 hover:border-gray-300 hover:text-gray-700'
                                ]"
                            >
                                Dashboard
                            </a>

                            <!-- Links de Administrador -->
                            <template v-if="tieneRol('administrador')">
                                <a 
                                    :href="route('admin.usuarios.index')"
                                    :class="[
                                        'inline-flex items-center px-1 pt-1 border-b-2 text-sm font-medium',
                                        estaActiva('admin.usuarios') 
                                            ? 'border-blue-500 text-gray-900' 
                                            : 'border-transparent text-gray-500 hover:border-gray-300 hover:text-gray-700'
                                    ]"
                                >
                                    Usuarios
                                </a>

                                <div class="relative inline-flex items-center px-1 pt-1">
                                    <button 
                                        @click="mostrarMenuReportes = !mostrarMenuReportes"
                                        :class="[
                                            'inline-flex items-center px-1 border-b-2 text-sm font-medium',
                                            estaActiva('admin.reportes') 
                                                ? 'border-blue-500 text-gray-900' 
                                                : 'border-transparent text-gray-500 hover:border-gray-300 hover:text-gray-700'
                                        ]"
                                    >
                                        Reportes
                                        <svg class="ml-1 h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
                                        </svg>
                                    </button>

                                    <!-- Dropdown Menu -->
                                    <div 
                                        v-show="mostrarMenuReportes"
                                        @click="mostrarMenuReportes = false"
                                        class="absolute top-full left-0 mt-2 w-48 rounded-md shadow-lg bg-white ring-1 ring-black ring-opacity-5 z-50"
                                    >
                                        <div class="py-1">
                                            <a :href="route('admin.reportes.usuarios')" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100">
                                                Usuarios
                                            </a>
                                            <a :href="route('admin.reportes.accesos')" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100">
                                                Accesos
                                            </a>
                                            <a :href="route('admin.reportes.actividad')" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100">
                                                Actividad
                                            </a>
                                        </div>
                                    </div>
                                </div>
                            </template>
                        </div>
                    </div>

                    <!-- User Menu -->
                    <div class="hidden sm:ml-6 sm:flex sm:items-center">
                        <div class="relative">
                            <button 
                                @click="mostrarMenuUsuario = !mostrarMenuUsuario"
                                class="flex items-center text-sm font-medium text-gray-500 hover:text-gray-700 focus:outline-none"
                            >
                                <div class="h-8 w-8 rounded-full bg-gray-300 flex items-center justify-center text-gray-600 font-semibold mr-2">
                                    {{ $page.props.auth?.user?.nombre?.charAt(0) || 'U' }}{{ $page.props.auth?.user?.apellido?.charAt(0) || '' }}
                                </div>
                                <span>{{ $page.props.auth?.user?.nombre || 'Usuario' }}</span>
                                <svg class="ml-1 h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
                                </svg>
                            </button>

                            <!-- Dropdown Menu -->
                            <div 
                                v-show="mostrarMenuUsuario"
                                @click="mostrarMenuUsuario = false"
                                class="absolute right-0 mt-2 w-48 rounded-md shadow-lg bg-white ring-1 ring-black ring-opacity-5 z-50"
                            >
                                <div class="py-1">
                                    <a :href="route('perfil.show')" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100">
                                        Mi Perfil
                                    </a>
                                    <form @submit.prevent="logout" class="block">
                                        <button type="submit" class="w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100">
                                            Cerrar Sesión
                                        </button>
                                    </form>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Mobile menu button -->
                    <div class="flex items-center sm:hidden">
                        <button 
                            @click="mostrarMenuMovil = !mostrarMenuMovil"
                            class="inline-flex items-center justify-center p-2 rounded-md text-gray-400 hover:text-gray-500 hover:bg-gray-100"
                        >
                            <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
                            </svg>
                        </button>
                    </div>
                </div>
            </div>

            <!-- Mobile menu -->
            <div v-show="mostrarMenuMovil" class="sm:hidden border-t border-gray-200">
                <div class="pt-2 pb-3 space-y-1">
                    <a :href="route('dashboard')" class="block pl-3 pr-4 py-2 border-l-4 text-base font-medium border-blue-500 text-blue-700 bg-blue-50">
                        Dashboard
                    </a>
                    
                    <template v-if="tieneRol('administrador')">
                        <a :href="route('admin.usuarios.index')" class="block pl-3 pr-4 py-2 border-l-4 text-base font-medium border-transparent text-gray-600 hover:bg-gray-50">
                            Usuarios
                        </a>
                        <a :href="route('admin.reportes.usuarios')" class="block pl-3 pr-4 py-2 border-l-4 text-base font-medium border-transparent text-gray-600 hover:bg-gray-50">
                            Reportes
                        </a>
                    </template>
                </div>
                
                <div class="pt-4 pb-3 border-t border-gray-200">
                    <div class="px-4">
                        <div class="text-base font-medium text-gray-800">{{ $page.props.auth?.user?.nombre || 'Usuario' }}</div>
                        <div class="text-sm font-medium text-gray-500">{{ $page.props.auth?.user?.email || '' }}</div>
                    </div>
                    <div class="mt-3 space-y-1">
                        <a :href="route('perfil.show')" class="block px-4 py-2 text-base font-medium text-gray-500 hover:bg-gray-100">
                            Mi Perfil
                        </a>
                        <form @submit.prevent="logout">
                            <button type="submit" class="w-full text-left block px-4 py-2 text-base font-medium text-gray-500 hover:bg-gray-100">
                                Cerrar Sesión
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </nav>

        <!-- Page Content -->
        <main>
            <!-- Flash Messages -->
            <div v-if="$page.props.flash?.success" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mt-4">
                <div class="bg-green-50 border-l-4 border-green-400 p-4 mb-4">
                    <div class="flex">
                        <div class="flex-shrink-0">
                            <svg class="h-5 w-5 text-green-400" fill="currentColor" viewBox="0 0 20 20">
                                <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                            </svg>
                        </div>
                        <div class="ml-3">
                            <p class="text-sm text-green-700">{{ $page.props.flash.success }}</p>
                        </div>
                    </div>
                </div>
            </div>

            <div v-if="$page.props.flash?.error" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mt-4">
                <div class="bg-red-50 border-l-4 border-red-400 p-4 mb-4">
                    <div class="flex">
                        <div class="flex-shrink-0">
                            <svg class="h-5 w-5 text-red-400" fill="currentColor" viewBox="0 0 20 20">
                                <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.707 7.293a1 1 0 00-1.414 1.414L8.586 10l-1.293 1.293a1 1 0 101.414 1.414L10 11.414l1.293 1.293a1 1 0 001.414-1.414L11.414 10l1.293-1.293a1 1 0 00-1.414-1.414L10 8.586 8.707 7.293z" clip-rule="evenodd"/>
                            </svg>
                        </div>
                        <div class="ml-3">
                            <p class="text-sm text-red-700">{{ $page.props.flash.error }}</p>
                        </div>
                    </div>
                </div>
            </div>

            <slot />
        </main>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { usePage, router } from '@inertiajs/vue3';

const page = usePage();
const mostrarMenuUsuario = ref(false);
const mostrarMenuReportes = ref(false);
const mostrarMenuMovil = ref(false);

const tieneRol = (rol) => {
    const roles = page.props.auth?.user?.roles || [];
    return roles.some(r => r.nombre === rol);
};

const estaActiva = (rutaNombre) => {
    return window.location.pathname.includes(rutaNombre.replace('.', '/'));
};

const logout = () => {
    router.post(route('logout'));
};
</script>