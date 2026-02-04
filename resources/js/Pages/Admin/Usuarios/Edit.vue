<template>
    <AuthLayout>
        <div class="max-w-3xl mx-auto space-y-6">
            <div>
                <h1 class="text-3xl font-bold text-gray-900">Editar Usuario</h1>
                <p class="mt-1 text-sm text-gray-600">Modifica los datos del usuario</p>
            </div>

            <form @submit.prevent="submit" class="bg-white shadow rounded-lg p-6 space-y-6">
                <!-- Información Personal -->
                <div class="border-b border-gray-200 pb-4">
                    <h3 class="text-lg font-medium text-gray-900">Información Personal</h3>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <!-- Nombre -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Nombre *</label>
                        <input v-model="form.nombre" type="text" required class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary focus:ring-primary sm:text-sm">
                        <p v-if="errors.nombre" class="mt-1 text-sm text-red-600">{{ errors.nombre }}</p>
                    </div>

                    <!-- Apellido -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Apellido *</label>
                        <input v-model="form.apellido" type="text" required class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary focus:ring-primary sm:text-sm">
                        <p v-if="errors.apellido" class="mt-1 text-sm text-red-600">{{ errors.apellido }}</p>
                    </div>

                    <!-- Email -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Email *</label>
                        <input v-model="form.email" type="email" required class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary focus:ring-primary sm:text-sm">
                        <p v-if="errors.email" class="mt-1 text-sm text-red-600">{{ errors.email }}</p>
                    </div>

                    <!-- Teléfono -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Teléfono</label>
                        <input v-model="form.telefono" type="text" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary focus:ring-primary sm:text-sm">
                        <p v-if="errors.telefono" class="mt-1 text-sm text-red-600">{{ errors.telefono }}</p>
                    </div>
                </div>

                <!-- Contraseña (Opcional) -->
                <div class="border-b border-gray-200 pb-4">
                    <h3 class="text-lg font-medium text-gray-900">Cambiar Contraseña (Opcional)</h3>
                    <p class="mt-1 text-sm text-gray-500">Deja en blanco si no deseas cambiar la contraseña</p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <!-- Password -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Nueva Contraseña</label>
                        <input v-model="form.password" type="password" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary focus:ring-primary sm:text-sm">
                        <p v-if="errors.password" class="mt-1 text-sm text-red-600">{{ errors.password }}</p>
                    </div>

                    <!-- Password Confirmation -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Confirmar Contraseña</label>
                        <input v-model="form.password_confirmation" type="password" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary focus:ring-primary sm:text-sm">
                    </div>
                </div>

                <!-- Roles -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Roles *</label>
                    <div class="space-y-2">
                        <div v-for="rol in roles" :key="rol.id" class="flex items-center">
                            <input :id="`rol-${rol.id}`" v-model="form.roles" type="checkbox" :value="rol.id" class="h-4 w-4 text-primary focus:ring-primary border-gray-300 rounded">
                            <label :for="`rol-${rol.id}`" class="ml-2 block text-sm text-gray-900">
                                {{ rol.nombre }}
                                <span v-if="rol.descripcion" class="text-gray-500">- {{ rol.descripcion }}</span>
                            </label>
                        </div>
                    </div>
                    <p v-if="errors.roles" class="mt-1 text-sm text-red-600">{{ errors.roles }}</p>
                </div>

                <!-- Botones -->
                <div class="flex justify-end gap-3 pt-6 border-t border-gray-200">
                    <a :href="route('admin.usuarios.index')" class="px-4 py-2 border border-gray-300 rounded-md text-sm font-medium text-gray-700 hover:bg-gray-50">
                        Cancelar
                    </a>
                    <button type="submit" :disabled="processing" class="px-4 py-2 bg-primary border border-transparent rounded-md text-sm font-medium text-white hover:bg-blue-700 disabled:opacity-50">
                        <span v-if="processing">Actualizando...</span>
                        <span v-else>Actualizar Usuario</span>
                    </button>
                </div>
            </form>
        </div>
    </AuthLayout>
</template>

<script setup>
import { reactive, ref } from 'vue';
import { router } from '@inertiajs/vue3';
import AuthLayout from '@/Layouts/AuthLayout.vue';

const props = defineProps({
    usuario: Object,
    roles: Array,
    errors: Object,
});

const processing = ref(false);

const form = reactive({
    nombre: props.usuario.nombre,
    apellido: props.usuario.apellido,
    email: props.usuario.email,
    telefono: props.usuario.telefono,
    password: '',
    password_confirmation: '',
    roles: props.usuario.roles.map(r => r.id),
});

function submit() {
    processing.value = true;
    router.put(route('admin.usuarios.update', props.usuario.id), form, {
        onFinish: () => {
            processing.value = false;
        },
    });
}
</script>