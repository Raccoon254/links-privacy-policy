<script>
	import { Shield, Database, Lock, Eye, Mail, Calendar } from 'lucide-svelte';
</script>

<svelte:head>
	<title>Privacy Policy - Links App</title>
	<meta name="description" content="Privacy Policy for Links - Your personal link management app" />
</svelte:head>

<div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100">
	<!-- Header -->
	<header class="bg-white shadow-sm">
		<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
			<div class="flex items-center gap-4">
				<img src="/logo_transparent.png" alt="Links Logo" class="h-12 w-12" />
				<h1 class="text-3xl font-bold text-gray-900">Links</h1>
			</div>
		</div>
	</header>

	<!-- Main Content -->
	<main class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
		<div class="bg-white rounded-2xl shadow-xl p-8 md:p-12">
			<!-- Title Section -->
			<div class="text-center mb-12">
				<div class="inline-flex items-center justify-center w-16 h-16 bg-blue-100 rounded-full mb-4">
					<Shield class="w-8 h-8 text-blue-600" />
				</div>
				<h2 class="text-4xl font-bold text-gray-900 mb-4">Privacy Policy</h2>
				<div class="flex items-center justify-center gap-2 text-gray-600">
					<Calendar class="w-4 h-4" />
					<p class="text-sm">Last Updated: December 1, 2024</p>
				</div>
			</div>

			<!-- Introduction -->
			<section class="mb-10">
				<p class="text-lg text-gray-700 leading-relaxed">
					Welcome to Links! We are committed to protecting your privacy. This Privacy Policy explains
					how our app handles your information.
				</p>
			</section>

			<!-- Data Collection -->
			<section class="mb-10">
				<div class="flex items-center gap-3 mb-4">
					<div class="w-10 h-10 bg-green-100 rounded-lg flex items-center justify-center">
						<Database class="w-5 h-5 text-green-600" />
					</div>
					<h3 class="text-2xl font-semibold text-gray-900">Data We Collect</h3>
				</div>
				<div class="bg-green-50 border-l-4 border-green-500 p-6 rounded-r-lg">
					<p class="text-lg font-semibold text-green-900 mb-2">None!</p>
					<p class="text-gray-700">
						Links does not collect, transmit, or store any personal information. All your data stays
						on your device.
					</p>
				</div>
			</section>

			<!-- Data Storage -->
			<section class="mb-10">
				<div class="flex items-center gap-3 mb-4">
					<div class="w-10 h-10 bg-blue-100 rounded-lg flex items-center justify-center">
						<Lock class="w-5 h-5 text-blue-600" />
					</div>
					<h3 class="text-2xl font-semibold text-gray-900">How Your Data is Stored</h3>
				</div>
				<div class="space-y-4 text-gray-700">
					<p>
						Links stores all your data locally on your device using Android's secure local storage
						system. This includes:
					</p>
					<ul class="list-disc list-inside space-y-2 ml-4">
						<li>Your saved links and their URLs</li>
						<li>Titles and notes you add to links</li>
						<li>Categories you create</li>
						<li>App preferences and settings</li>
					</ul>
					<p class="font-semibold text-gray-900 mt-4">
						Your data never leaves your device and is not shared with anyone, including us.
					</p>
				</div>
			</section>

			<!-- No Third Party Services -->
			<section class="mb-10">
				<div class="flex items-center gap-3 mb-4">
					<div class="w-10 h-10 bg-purple-100 rounded-lg flex items-center justify-center">
						<Eye class="w-5 h-5 text-purple-600" />
					</div>
					<h3 class="text-2xl font-semibold text-gray-900">No Third-Party Services</h3>
				</div>
				<div class="text-gray-700 space-y-3">
					<p>Links does not use any third-party services, including:</p>
					<ul class="list-disc list-inside space-y-2 ml-4">
						<li>No analytics or tracking</li>
						<li>No advertisements</li>
						<li>No cloud storage or sync services</li>
						<li>No external APIs or servers</li>
					</ul>
				</div>
			</section>

			<!-- Internet Permissions -->
			<section class="mb-10">
				<div class="flex items-center gap-3 mb-4">
					<div class="w-10 h-10 bg-amber-100 rounded-lg flex items-center justify-center">
						<Shield class="w-5 h-5 text-amber-600" />
					</div>
					<h3 class="text-2xl font-semibold text-gray-900">Internet Permission</h3>
				</div>
				<div class="bg-amber-50 border-l-4 border-amber-500 p-6 rounded-r-lg">
					<p class="text-gray-700">
						The app requires internet permission to allow you to open and visit the links you've
						saved. This permission is only used when you tap on a link to open it in your browser.
						<strong class="text-amber-900">
							No data is transmitted over the internet by the app itself.
						</strong>
					</p>
				</div>
			</section>

			<!-- Data Security -->
			<section class="mb-10">
				<div class="flex items-center gap-3 mb-4">
					<div class="w-10 h-10 bg-red-100 rounded-lg flex items-center justify-center">
						<Lock class="w-5 h-5 text-red-600" />
					</div>
					<h3 class="text-2xl font-semibold text-gray-900">Data Security</h3>
				</div>
				<div class="text-gray-700 space-y-3">
					<p>
						Your data is protected by Android's built-in security mechanisms. Since everything is
						stored locally:
					</p>
					<ul class="list-disc list-inside space-y-2 ml-4">
						<li>Only you have access to your data</li>
						<li>Data is protected by your device's security (PIN, fingerprint, etc.)</li>
						<li>Data is automatically deleted when you uninstall the app</li>
					</ul>
				</div>
			</section>

			<!-- Your Rights -->
			<section class="mb-10">
				<div class="flex items-center gap-3 mb-4">
					<div class="w-10 h-10 bg-indigo-100 rounded-lg flex items-center justify-center">
						<Shield class="w-5 h-5 text-indigo-600" />
					</div>
					<h3 class="text-2xl font-semibold text-gray-900">Your Rights</h3>
				</div>
				<div class="text-gray-700 space-y-3">
					<p>Since all data is stored locally on your device, you have complete control:</p>
					<ul class="list-disc list-inside space-y-2 ml-4">
						<li>View, edit, or delete any saved link at any time</li>
						<li>Delete all data by uninstalling the app</li>
						<li>Export your data using Android's backup features</li>
					</ul>
				</div>
			</section>

			<!-- Changes to Policy -->
			<section class="mb-10">
				<div class="flex items-center gap-3 mb-4">
					<div class="w-10 h-10 bg-gray-100 rounded-lg flex items-center justify-center">
						<Calendar class="w-5 h-5 text-gray-600" />
					</div>
					<h3 class="text-2xl font-semibold text-gray-900">Changes to This Policy</h3>
				</div>
				<div class="text-gray-700">
					<p>
						We may update this Privacy Policy from time to time. Any changes will be posted on this
						page with an updated revision date.
					</p>
				</div>
			</section>

			<!-- Contact -->
			<section class="mb-10">
				<div class="flex items-center gap-3 mb-4">
					<div class="w-10 h-10 bg-blue-100 rounded-lg flex items-center justify-center">
						<Mail class="w-5 h-5 text-blue-600" />
					</div>
					<h3 class="text-2xl font-semibold text-gray-900">Contact Us</h3>
				</div>
				<div class="text-gray-700">
					<p>
						If you have any questions about this Privacy Policy, please contact us at:
						<a
							href="mailto:privacy@linksapp.com"
							class="text-blue-600 hover:text-blue-800 font-medium underline"
						>
							privacy@linksapp.com
						</a>
					</p>
				</div>
			</section>

			<!-- Summary Box -->
			<div class="bg-gradient-to-r from-blue-500 to-indigo-600 rounded-xl p-8 text-white">
				<h3 class="text-2xl font-bold mb-4">Privacy Summary</h3>
				<div class="space-y-3">
					<div class="flex items-start gap-3">
						<Shield class="w-6 h-6 mt-1 flex-shrink-0" />
						<p>We don't collect any personal information</p>
					</div>
					<div class="flex items-start gap-3">
						<Database class="w-6 h-6 mt-1 flex-shrink-0" />
						<p>All data stays on your device</p>
					</div>
					<div class="flex items-start gap-3">
						<Eye class="w-6 h-6 mt-1 flex-shrink-0" />
						<p>No tracking, ads, or third-party services</p>
					</div>
					<div class="flex items-start gap-3">
						<Lock class="w-6 h-6 mt-1 flex-shrink-0" />
						<p>You have complete control over your data</p>
					</div>
				</div>
			</div>
		</div>
	</main>

	<!-- Footer -->
	<footer class="bg-white mt-12 border-t border-gray-200">
		<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
			<div class="flex flex-col md:flex-row items-center justify-between gap-4">
				<div class="flex items-center gap-3">
					<img src="/logo_transparent.png" alt="Links Logo" class="h-8 w-8" />
					<span class="text-gray-600">Links - Your Personal Link Manager</span>
				</div>
				<p class="text-sm text-gray-500">© 2024 Links. All rights reserved.</p>
			</div>
		</div>
	</footer>
</div>
