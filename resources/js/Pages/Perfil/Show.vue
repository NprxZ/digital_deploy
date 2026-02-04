<template>
    <AuthLayout>
        <div class="py-6">
            <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
                <!-- Header -->
                <div class="mb-6">
                    <h2 class="text-2xl font-bold leading-7 text-gray-900">
                        Mi Perfil
                    </h2>
                    <p class="mt-1 text-sm text-gray-600">
                        Administra tu información personal y preferencias.
                    </p>
                </div>

                <!-- Información Personal -->
                <div class="bg-white shadow rounded-lg mb-6">
                    <div class="px-4 py-5 sm:p-6">
                        <h3 class="text-lg font-medium leading-6 text-gray-900 mb-4">
                            Información Personal
                        </h3>
                        
                        <form @submit.prevent="actualizarPerfil" class="space-y-4">
                            <div class="grid grid-cols-1 gap-4 sm:grid-cols-2">
                                <!-- Nombre -->
                                <div>
                                    <label class="block text-sm font-medium text-gray-700">Nombre</label>
                                    <input 
                                        v-model="formPerfil.nombre" 
                                        type="text" 
                                        disabled
                                        class="mt-1 bg-gray-100 shadow-sm block w-full sm:text-sm border-gray-300 rounded-md"
                                    >
                                    <p class="mt-1 text-xs text-gray-500">Contacta al administrador para cambiar tu nombre</p>
                                </div>

                                <!-- Apellido -->
                                <div>
                                    <label class="block text-sm font-medium text-gray-700">Apellido</label>
                                    <input 
                                        v-model="formPerfil.apellido" 
                                        type="text" 
                                        disabled
                                        class="mt-1 bg-gray-100 shadow-sm block w-full sm:text-sm border-gray-300 rounded-md"
                                    >
                                    <p class="mt-1 text-xs text-gray-500">Contacta al administrador para cambiar tu apellido</p>
                                </div>

                                <!-- Email -->
                                <div>
                                    <label class="block text-sm font-medium text-gray-700">Email</label>
                                    <input 
                                        v-model="formPerfil.email" 
                                        type="email" 
                                        disabled
                                        class="mt-1 bg-gray-100 shadow-sm block w-full sm:text-sm border-gray-300 rounded-md"
                                    >
                                    <p class="mt-1 text-xs text-gray-500">Contacta al administrador para cambiar tu email</p>
                                </div>

                                <!-- Teléfono -->
                                <div>
                                    <label class="block text-sm font-medium text-gray-700">Teléfono</label>
                                    <input 
                                        v-model="formPerfil.telefono" 
                                        type="tel" 
                                        class="mt-1 shadow-sm focus:ring-blue-500 focus:border-blue-500 block w-full sm:text-sm border-gray-300 rounded-md"
                                    >
                                </div>

                                <!-- Fecha de Nacimiento -->
                                <div>
                                    <label class="block text-sm font-medium text-gray-700">Fecha de Nacimiento</label>
                                    <input 
                                        v-model="formPerfil.fecha_nacimiento" 
                                        type="date" 
                                        class="mt-1 shadow-sm focus:ring-blue-500 focus:border-blue-500 block w-full sm:text-sm border-gray-300 rounded-md"
                                    >
                                </div>

                                <!-- Género -->
                                <div>
                                    <label class="block text-sm font-medium text-gray-700">Género</label>
                                    <select 
                                        v-model="formPerfil.genero" 
                                        class="mt-1 shadow-sm focus:ring-blue-500 focus:border-blue-500 block w-full sm:text-sm border-gray-300 rounded-md"
                                    >
                                        <option value="">Seleccionar...</option>
                                        <option value="masculino">Masculino</option>
                                        <option value="femenino">Femenino</option>
                                        <option value="otro">Otro</option>
                                        <option value="prefiero_no_decir">Prefiero no decir</option>
                                    </select>
                                </div>
                            </div>

                            <!-- Dirección -->
                            <div>
                                <label class="block text-sm font-medium text-gray-700">Dirección</label>
                                <textarea 
                                    v-model="formPerfil.direccion" 
                                    rows="3"
                                    class="mt-1 shadow-sm focus:ring-blue-500 focus:border-blue-500 block w-full sm:text-sm border-gray-300 rounded-md"
                                ></textarea>
                            </div>

                            <!-- Botón Guardar -->
                            <div class="flex justify-end">
                                <button 
                                    type="submit" 
                                    :disabled="formPerfil.processing"
                                    class="px-4 py-2 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-blue-600 hover:bg-blue-700 disabled:opacity-50"
                                >
                                    {{ formPerfil.processing ? 'Guardando...' : 'Guardar Cambios' }}
                                </button>
                            </div>
                        </form>
                    </div>
                </div>

                <!-- Foto de Perfil -->
                <div class="bg-white shadow rounded-lg mb-6">
                    <div class="px-4 py-5 sm:p-6">
                        <h3 class="text-lg font-medium leading-6 text-gray-900 mb-4">
                            Foto de Perfil
                        </h3>
                        
                        <div class="flex items-center space-x-6">
                            <div class="flex-shrink-0">
                                <div v-if="usuario.foto_url" class="h-24 w-24 rounded-full overflow-hidden">
                                    <img :src="`/storage/${usuario.foto_url}`" alt="Foto de perfil" class="h-full w-full object-cover">
                                </div>
                                <div v-else class="h-24 w-24 rounded-full bg-gray-300 flex items-center justify-center text-gray-600 text-2xl font-semibold">
                                    {{ usuario.nombre.charAt(0) }}{{ usuario.apellido.charAt(0) }}
                                </div>
                            </div>
                            
                            <div class="flex-1">
                                <input 
                                    ref="fotoInput"
                                    type="file" 
                                    accept="image/*"
                                    class="hidden"
                                    @change="subirFoto"
                                >
                                
                                <div class="flex space-x-3">
                                    <button 
                                        @click="$refs.fotoInput.click()"
                                        type="button"
                                        class="px-4 py-2 border border-gray-300 rounded-md shadow-sm text-sm font-medium text-gray-700 bg-white hover:bg-gray-50"
                                    >
                                        {{ usuario.foto_url ? 'Cambiar Foto' : 'Subir Foto' }}
                                    </button>
                                    
                                    <button 
                                        v-if="usuario.foto_url"
                                        @click="eliminarFoto"
                                        type="button"
                                        class="px-4 py-2 border border-red-300 rounded-md shadow-sm text-sm font-medium text-red-700 bg-white hover:bg-red-50"
                                    >
                                        Eliminar Foto
                                    </button>
                                </div>
                                
                                <p class="mt-2 text-xs text-gray-500">
                                    JPG, PNG o GIF. Máximo 2MB.
                                </p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Información de Cuenta -->
                <div class="bg-white shadow rounded-lg mb-6">
                    <div class="px-4 py-5 sm:p-6">
                        <h3 class="text-lg font-medium leading-6 text-gray-900 mb-4">
                            Información de Cuenta
                        </h3>
                        
                        <dl class="grid grid-cols-1 gap-4 sm:grid-cols-2">
                            <div>
                                <dt class="text-sm font-medium text-gray-500">Roles</dt>
                                <dd class="mt-1">
                                    <span 
                                        v-for="rol in usuario.roles" 
                                        :key="rol.id"
                                        class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full bg-blue-100 text-blue-800 mr-1"
                                    >
                                        {{ rol.nombre }}
                                    </span>
                                </dd>
                            </div>
                            
                            <div>
                                <dt class="text-sm font-medium text-gray-500">Estado de Email</dt>
                                <dd class="mt-1">
                                    <span 
                                        :class="usuario.email_verificado ? 'bg-green-100 text-green-800' : 'bg-yellow-100 text-yellow-800'"
                                        class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full"
                                    >
                                        {{ usuario.email_verificado ? 'Verificado' : 'No Verificado' }}
                                    </span>
                                </dd>
                            </div>
                            
                            <div>
                                <dt class="text-sm font-medium text-gray-500">Miembro desde</dt>
                                <dd class="mt-1 text-sm text-gray-900">{{ formatDate(usuario.created_at) }}</dd>
                            </div>
                            
                            <div v-if="usuario.ultimo_login_at">
                                <dt class="text-sm font-medium text-gray-500">Último acceso</dt>
                                <dd class="mt-1 text-sm text-gray-900">{{ formatDateTime(usuario.ultimo_login_at) }}</dd>
                            </div>
                        </dl>
                    </div>
                </div>

                <!-- Cambiar Contraseña -->
                <div class="bg-white shadow rounded-lg">
                    <div class="px-4 py-5 sm:p-6">
                        <h3 class="text-lg font-medium leading-6 text-gray-900 mb-4">
                            Cambiar Contraseña
                        </h3>
                        
                        <form @submit.prevent="cambiarPassword" class="space-y-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700">Contraseña Actual</label>
                                <input 
                                    v-model="formPassword.current_password" 
                                    type="password" 
                                    class="mt-1 shadow-sm focus:ring-blue-500 focus:border-blue-500 block w-full sm:text-sm border-gray-300 rounded-md"
                                >
                                <p v-if="formPassword.errors.current_password" class="mt-1 text-sm text-red-600">
                                    {{ formPassword.errors.current_password }}
                                </p>
                            </div>

                            <div>
                                <label class="block text-sm font-medium text-gray-700">Nueva Contraseña</label>
                                <input 
                                    v-model="formPassword.password" 
                                    type="password" 
                                    class="mt-1 shadow-sm focus:ring-blue-500 focus:border-blue-500 block w-full sm:text-sm border-gray-300 rounded-md"
                                >
                                <p v-if="formPassword.errors.password" class="mt-1 text-sm text-red-600">
                                    {{ formPassword.errors.password }}
                                </p>
                            </div>

                            <div>
                                <label class="block text-sm font-medium text-gray-700">Confirmar Nueva Contraseña</label>
                                <input 
                                    v-model="formPassword.password_confirmation" 
                                    type="password" 
                                    class="mt-1 shadow-sm focus:ring-blue-500 focus:border-blue-500 block w-full sm:text-sm border-gray-300 rounded-md"
                                >
                            </div>

                            <div class="flex justify-end">
                                <button 
                                    type="submit" 
                                    :disabled="formPassword.processing"
                                    class="px-4 py-2 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-blue-600 hover:bg-blue-700 disabled:opacity-50"
                                >
                                    {{ formPassword.processing ? 'Cambiando...' : 'Cambiar Contraseña' }}
                                </button>
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </AuthLayout>
</template>

<script setup>
import AuthLayout from '@/Components/AuthLayout.vue';
import { useForm } from '@inertiajs/vue3';

const props = defineProps({
    usuario: Object,
});

const formPerfil = useForm({
    nombre: props.usuario.nombre,
    apellido: props.usuario.apellido,
    email: props.usuario.email,
    telefono: props.usuario.telefono || '',
    fecha_nacimiento: props.usuario.perfil?.fecha_nacimiento || '',
    genero: props.usuario.perfil?.genero || '',
    direccion: props.usuario.perfil?.direccion || '',
});

const formPassword = useForm({
    current_password: '',
    password: '',
    password_confirmation: '',
});

const actualizarPerfil = () => {
    formPerfil.post(route('perfil.update'), {
        preserveScroll: true,
        onSuccess: () => {
            // Mensaje de éxito
        },
    });
};

const cambiarPassword = () => {
    formPassword.put(route('user-password.update'), {
        preserveScroll: true,
        onSuccess: () => {
            formPassword.reset();
        },
    });
};

const subirFoto = (event) => {
    const file = event.target.files[0];
    if (file) {
        const formData = new FormData();
        formData.append('photo', file);
        
        useForm(formData).post(route('perfil.photo.update'), {
            preserveScroll: true,
        });
    }
};

const eliminarFoto = () => {
    if (confirm('¿Estás seguro de eliminar tu foto de perfil?')) {
        useForm({}).delete(route('perfil.photo.delete'), {
            preserveScroll: true,
        });
    }
};

const formatDate = (date) => {
    return new Date(date).toLocaleDateString('es-MX', {
        year: 'numeric',
        month: 'long',
        day: 'numeric',
    });
};

const formatDateTime = (date) => {
    return new Date(date).toLocaleString('es-MX', {
        year: 'numeric',
        month: 'short',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit',
    });
};
</script>